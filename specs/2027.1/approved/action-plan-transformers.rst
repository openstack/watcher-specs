..
 This work is licensed under a Creative Commons Attribution 3.0 Unported
 License.

 http://creativecommons.org/licenses/by/3.0/legalcode

==================================
Action Plan Transformers Framework
==================================

https://blueprints.launchpad.net/watcher/+spec/action-plan-transformers

Watcher audits produce Action Plans composed of actions, such as migrations,
to achieve strategy goals such as workload balance, consolidation, or zone
migration. However, there is no standardized mechanism across strategies to
control how to order, group, and prioritize the actions in an Action Plan.
This specification proposes a composable framework of single-purpose,
chainable transformation steps called **Action Transformers** that operate
during the planner phase of audit execution.

Problem Description
===================

The Watcher `planner`_ is responsible for taking the `Solution`_ produced by
a `Strategy`_ and building an `Action Plan`_ that defines the order,
dependencies, and parallelization of actions. Currently, the ordering and
grouping logic is embedded monolithically in each planner implementation. The
existing weight planner assigns static weights per action type and a fixed
parallelization factor, but it has no awareness of operational constraints
such as:

* Per-host parallel migration limits enforced by Nova.
* The need to drain specific hosts before others in maintenance scenarios.
* Grouping and ordering actions by instance characteristics.

Each time a new ordering or grouping requirement arises, the planner code
must be modified or a new planner must be written. There is no way for a
strategy developer to compose ordering behaviors from reusable
building blocks. This leads to duplicated logic across planners,
inflexible action scheduling that does not adapt to real-world operational
constraints, and inconsistent configurations.

Use Cases
---------

* As a developer, I want to compose tested ordering and dependency rules
  for all the strategies without duplicating an entire planner.
* As an operator, I want to configure per-action parallelization limits
  consistently across all the strategies in my deployment.
* As an operator, I want to order migration actions in an interleaved
  distribution by source compute node so that consecutive migrations do not
  originate from the same host.

Proposed Change
===============

This spec introduces **Action Transformers**: composable transformation
steps that operate on the list of actions produced by a strategy's solution
during the planner phase. Each transformer performs one single-purpose
transformation: reordering, grouping, or setting parent dependencies between
actions. A transformer does not add, remove, or modify action type
parameters; it only changes their order or dependency relations.

This spec also introduces the **composable planner** architecture: an
abstract base class ``ComposablePlanner`` derived from ``BasePlanner``
that implements **all** the ordering and dependency-setting logic through
an Action Transformers chain. Concrete subclasses define their specific
Action Transformers chain and are registered as stevedore planner plugins.
A single composable planner ``DefaultComposablePlanner`` will implement
all the required ordering and dependency-setting logic for every in-tree
strategy.

The existing planners (weight, workload stabilization, node resource
consolidation) are preserved unchanged. Operators will opt into the new
architecture by selecting a composable planner.

Current Planner Workflow
------------------------

To understand the proposed change, it is important to document how the
existing planner workflow operates. Taking the weight planner as reference,
the current sequence is:

1. The strategy produces a ``Solution`` containing actions as plain
   dictionaries with ``action_type`` and ``input_parameters``. At this
   stage actions have no UUIDs and no parent dependencies.

2. The planner creates an ``ActionPlan`` object.

3. The planner creates **in-memory** ``Action`` objects from the solution
   dictionaries. Each Action receives a generated UUID and an empty
   ``parents`` list. These objects are not yet persisted to the database.

4. The planner applies its ordering logic (weight-based sorting,
   parallelization chunking) and assigns ``parents`` on the in-memory
   Action objects by appending parent UUIDs to each action's ``parents``
   list.

5. The planner creates efficacy indicators in the database from the
   solution's efficacy indicator data.

6. The planner persists all Action objects to the database by calling
   ``action.create()`` on each one.

The existing planners (weight, workload stabilization, node resource
consolidation) each embed their own ordering logic in step 4. This logic
is monolithic, non-composable, and differs across planners despite
solving similar problems (sorting by priority, serializing actions on
the same resource, setting parallelization boundaries).

Planner Selection
-----------------

Add ``composable_planner`` to ``[watcher_planner]``, defaulting to ``None``:

* When unset, retain the current selection flow using
  ``solution.strategy.planner`` and the existing monolithic planners.
* When set, use the named ``ComposablePlanner`` subclass for all strategies,
  with no per-strategy overrides. Unknown names and non-composable plugins
  are configuration errors.

Additional concrete planners may be introduced later, each with a tested
chain compatible with all in-tree strategies.

ComposablePlanner Architecture and Workflow
-------------------------------------------

The base class manages object creation, chain execution, validation, and
persistence. Concrete subclasses define the chain::

    class ComposablePlanner(BasePlanner):
        @property
        @abc.abstractmethod
        def transformers(self):
            """Return an ordered sequence of transformer classes."""
            raise NotImplementedError()

        def schedule(self, context, audit_id, solution):
            # Steps 1-6 as described above are performed by the base class
            # and are not overridden by the concrete planner.
            # The concrete planner only needs to implement the transformer chain.

    class DefaultComposablePlanner(ComposablePlanner):
        @property
        def transformers(self):
            return (
                WeightOrderTransformer,
                SourceHostInterleaveTransformer,
                ParallelizationTransformer,
            )

The ComposablePlanner ``schedule()`` creates an Action Plan, builds in-memory
Action objects, orders them and sets parents, then persists indicators and
actions.

1. Receive the Solution, including its action dictionaries and a audit id and
   creates an ActionPlan object. If the Solution is empty, the ActionPlan is
   marked as
   ``SUCCEEDED``.
2. Validate the parameter structure and create in-memory Action objects
   with generated UUIDs and empty ``parents`` lists. Retain their original
   solution order for the first transformer.
3. Run the transformer chain in the order defined by the concrete planner.
   Each transformer receives the output of the previous one.
4. Validate the final dependency graph, then persist the Action Plan,
   efficacy indicators, and actions.

No Action Plan is persisted before transformation and validation succeed.
Persistence must be atomic across the plan, indicators, and actions: a
write failure must not leave a partially populated ``RECOMMENDED`` plan.
Transformer or validation failures propagate through the existing audit
failure and notification paths. Transformers themselves never write to the
database.

Transformer Contract
--------------------

A transformer has a strictly scoped contract that defines what it can and
cannot do with the actions it receives.

The execution order in a Watcher Action Plan is determined by two mechanisms:

* **Parent dependencies.** Each action has a ``parents`` field: a list of
  action UUIDs that must complete successfully before this action can start.
  The applier will not begin an action until all of its parents have
  finished. This is the primary mechanism for expressing hard ordering
  constraints, such as "all migrations from host X must complete before
  host X is powered off".

* **Insertion order.** Actions that share the same set of parents are
  eligible to run concurrently, up to the configured parallelization
  factor. When more actions are eligible than the parallelization factor
  allows, the applier starts them in the order they were inserted into the
  Action Plan. As each running action completes, the next one in insertion
  order is started. This makes insertion order the tie-breaking mechanism
  for actions at the same dependency level.

**What a transformer CAN do:**

* **Set or modify parent dependencies.** A transformer may set the
  ``parents`` field on actions to introduce new hard ordering constraints.
  For example, a transformer that enforces "disable hosts before
  migrating instances" must add node disable actions to the parents list
  of the migrate actions.

* **Change insertion order.** A transformer may return the actions in a
  different order than it received them. The planner will preserve this
  order when persisting actions to the Action Plan.

**What a transformer MUST NOT do:**

* **Add or remove actions.** The returned list must contain exactly the
  same actions as the input list.

* **Modify action parameters.** A transformer must not change the action
  type, input parameters, target resource, or any other field that defines
  what the action does.

* **Modify efficacy indicators.** The solution's efficacy indicators are
  read-only context. A transformer must not alter them.

* **Persist anything to the database.** Transformers operate exclusively on
  in-memory Action objects that have not yet been persisted. Database
  writes are the sole responsibility of the planner after the transformer
  chain completes.

* **Call external service APIs.** A transformer must not make calls to
  OpenStack services (Nova, Neutron, Cinder, etc.) or any other external
  API. All the information a transformer needs to make ordering decisions
  must come from the action objects themselves (action type, input
  parameters, resource identifiers) or from the decision engine's cluster
  data model available through the solution context. This constraint
  ensures that transformers execute quickly, do not introduce external
  failure modes into the planning phase, and remain testable without a
  live OpenStack environment.

Interaction Between Transformers
--------------------------------

When multiple transformers are chained, each one receives the output of
the previous one. Developers defining a new ``ComposablePlanner`` subclass
must consider how transformers interact when composing the chain:

*  As the ordering is implemented as a sequential chain of independent,
   single-purpose transformers, later transformers may alter the element
   order established by earlier ones. However, because a guaranteed stable
   sorting algorithm is used, a transformer only reorders elements when
   their keys differ under its specific criterion, preserving the relative
   order from previous steps for all tied elements. This gives the pipeline
   a **last-wins precedence model**: transformers are arranged in reverse
   order of priority, from lowest-precedence tie-breaker to highest-precedence
   primary rule. Each stage refines the sequence according to its own rule
   without undoing prior sorting work.

* Parent dependencies are cumulative across the chain. A transformer
  adds parents but does not remove parents set by earlier transformers.
  The final dependency graph is the accumulation of all parent
  relationships set across the entire chain.

Transformer Interface
---------------------

A ``BaseActionPlanTransformer`` under the decision engine planner
module is a plain abstract base class::

    class BaseActionPlanTransformer(metaclass=abc.ABCMeta):
        #: Stable name used for strategy parameter namespacing and
        #: logging. Must be unique among transformers used in a chain.
        name = None

        def __init__(self, config=None):
            """Optional: receive the relevant oslo.config group/section."""
            self.config = config

        @abc.abstractmethod
        def transform(self, actions, solution, **kwargs):
            """
            :param actions: list of in-memory Action objects with UUIDs
                in their current order. Parents may already be set by
                earlier transformers in the chain.
            :param solution: the full Solution object for read-only
                context (e.g., efficacy indicators, strategy metadata,
                cluster data model).
            :returns: a new list of the same Action objects in the
                transformed order, with optionally modified parents.
            """
            raise NotImplementedError()

Concrete transformers are regular subclasses imported by the planner.
The planner instantiates each class in its chain (passing config where
needed) before calling ``transform``, which receives the list of in-memory
Action objects (already assigned UUIDs by the planner, not yet persisted)
and the full Solution object for read-only context. The solution parameter
allows transformers to make decisions based on strategy metadata and the
cluster data model. It returns a new list with the same actions
in a potentially different order and with optionally modified ``parents``.

Operational oslo.config options are registered explicitly by the modules
that own them (for example, the parallelization transformer module) and
imported into the planner's option registration so they appear in generated
sample configuration. Transformers without operational options register
nothing.

Transformers inputs: Configuration and Parameters
-------------------------------------------------

Transformers accept inputs from two distinct sources, separated by scope and
ownership:

* System-wide operational configuration: these primarily reflect the desired
  behavior of the transformers based on platform characteristics and cloud
  operator preferences, e.g. the parallelization factor for each action type,
  whether interleaving is enabled, etc. Those options will be registered in the
  oslo.config group ``watcher_action_transformers`` and will be available
  to be modified by the operator.

* Strategy-supplied parameters: for cases where the transformer needs to
  make decisions based on the strategy's specific requirements, e.g. the
  weights for the weight order transformer. These parameters are defined
  in the strategy's code and accessible via the ``planning_parameters``
  dictionary.

Each exposed option must have an in-code default value.

Built-in Transformers
---------------------

Transformer weight_order
~~~~~~~~~~~~~~~~~~~~~~~~

Sorts actions by a configurable priority and sets parent dependencies
between weight groups. All actions in a higher-weight group must
complete before actions in a lower-weight group can start. This
reproduces the type-based ordering currently embedded in the weight
planner.

**Strategy-supplied parameters:**

* ``weights``: comma-separated weight entries. Each entry is either
  ``action_type: weight`` or ``action_type.parameter.value: weight``. The
  latter matches a string-valued action input parameter exactly and takes
  precedence over a type-level match. The value must be a non-negative
  integer. Unmatched actions receive weight zero, the lowest priority.

A set of default weights per action type is defined in the transformer code
and can be overridden by the strategy-supplied parameters.

**Example: reproducing node resource consolidation ordering**

The existing ``NodeResourceConsolidationPlanner`` implements a
disable → migrate → enable lifecycle: first all compute services are
disabled, then migrations run, then services are re-enabled. This can
be implemented via the ``weight_order`` transformer by setting the following
weights in ``planning_parameters`` for the node_resource_consolidation
strategy::

    planning_parameters = {
      weights = {
        "change_nova_service_state": 30,
        "migrate": 20,
        "change_nova_service_state.state.enabled": 10,
      }
    }

With this configuration, ``weight_order`` creates three weight groups:

* Disable actions match only the type-level entry
  ``change_nova_service_state:30`` (weight 30) so any disable action will
  have no parents.
* Migrate actions match the type-level entry ``migrate:20``
  (weight 20) so any migrate action will have disable actions as parents.
* Finally, the enable actions match the parameter-level entry
  ``change_nova_service_state.state.enabled:10`` (weight 10) so any enable
  action will have all the migrate actions as parents.

Transformer source_host_interleave
~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~

Reorders migrate actions so that consecutive migrations do not originate
from the same source compute node (``input_parameters['source_node']``).
Given a set of migrations from hosts A, B, and C, the transformer
interleaves them (A, B, C, A, B, ...) rather than batching all migrations
from A first. This distributes the load across source hosts and respects
Nova's per-host parallel migration limits. First-seen host order and
per-host input order break ties. Actions without a source host retain
their relative order. This reordering applies only among migrations that
share identical parent sets, by insertion order only; it will not set any
parents between them.

**Configuration options:**

A boolean configuration ``source_host_interleave`` that defaults to ``True``
will be added to the ``watcher_action_transformers`` group. When enabled,
the transformer will reorder the actions as described above. When disabled,
the transformer will not reorder the actions and will leave them in the
order they were received.

Transformer parallelization
~~~~~~~~~~~~~~~~~~~~~~~~~~~

Limits concurrency within each action type by splitting actions into
chunks and adding parent dependencies between chunks. This operates on
top of any existing parent dependencies (e.g., those set by
``weight_order``), adding new parents without removing existing ones.
The previous insertion order is preserved when splitting into chunks.

**Configuration options:**

* ``max_parallel`` will be added to ``watcher_action_transformers``: A
  comma-separated list of concurrency limit entries using one of two
  formats:

  * ``<action_type>:<max_actions>`` sets the overall concurrency ceiling
    for all actions of ``<action_type>``.
  * ``<action_type>.<parameter>.<value>:<max_actions>`` sets a finer-grained
    concurrency limit for actions of ``<action_type>`` whose string-valued
    input ``<parameter>`` matches ``<value>`` exactly.

  Following precedence and validation rules will be applied:

  * Parameter-level rules take precedence over the type-level rule when
    chunking matching actions, while the type-level limit still acts as an
    overall cap for the action type as a whole.
  * A type-level entry (``<action_type>:<max_actions>``) is required whenever
    any parameter-level entry is defined for that action type.
  * ``<max_actions>`` must be a non-negative integer (``0`` indicates no
    concurrency limit).

DefaultComposablePlanner
------------------------

The ``DefaultComposablePlanner`` is the default planner that will be added.
It will use the following transformer chain:

1. ``weight_order`` transformer
2. ``source_host_interleave`` transformer
3. ``parallelization`` transformer

The first transformer will create by-type or by-type-and-parameter-value
weight groups, implemented using the ``parents`` list to identify which
actions belong to the same weight group and the order between them.
The ``source_host_interleave`` transformer will reorder the migration actions
that share the same parent set by modifying the insertion order only, based
on the source node. The ``parallelization`` transformer will split the actions
into chunks and add parent dependencies between chunks to limit the concurrency
of the actions within each chunk. As the previous order is preserved, the
actions in each chunk will retain the interleaved distribution.

This planner will be able to implement the logic required for all the in-tree
strategies. For the **Node resource consolidation** strategy, all required
disable actions precede migrations and enable actions follow the migrations. A
specific ``weights`` parameter will be required to be set for this strategy.
The current ``workload_stabilization`` planner implements specific logic to
handle the dependencies between migrations and resize actions for the same
instance. However, this logic is not actually used as the
``workload_stabilization`` strategy does not create resize actions at all, so
this will not be implemented in the planner.

Alternatives
------------

**Refactor existing planners in place.** Instead of introducing new
composable planners, the existing planners could be refactored to
extract their ordering logic into transformers. This was considered but
rejected because it forces all operators to adopt the new architecture
at once, with no way to fall back to the proven planner implementations
if issues arise. The new-planner approach allows operators to opt in
or keep the existing planners until they properly test and validate them.

**Extend the weight planner directly.** Each new ordering requirement could
be implemented as a new configuration option or code path in the weight
planner. This is the previous approach, but it makes the planner increasingly
complex and monolithic, and ordering logic was not reusable by other planners.

**Operator-configurable transformer chains.** Instead of defining chains
in code through planner subclasses, the transformer chain could be
specified as a configuration option (e.g.,
``transformers = weight_order,source_host_interleave,parallelization``).
This was considered but rejected because it gives operators more control
than is realistically valid: some transformer combinations may not make
sense, and invalid chains would produce incorrect Action Plans that are
difficult to diagnose. Defining chains in code ensures that every
combination has been explicitly designed and tested by a developer.

**ActionPlan transformers as stevedore plugins.** Instead of plain
classes, transformers could be registered as stevedore plugins so
out-of-tree transformers could extend the chain. This was considered
but rejected because transformer chains are not operator-configurable:
composing and validating a chain is non-trivial, incorrect combinations
are hard to test and diagnose, and Watcher will only support in-tree
composable planners with fixed, developer-defined chains.

Data Model Impact
-----------------

None

REST API Impact
---------------

None.

Security Impact
---------------

None.

Notifications Impact
--------------------

None.

Other End User Impact
---------------------

Action Plans created with the new planner will have different order and parent
relationships between actions than those produced by the existing planners,
improving the execution order of instance migration actions.

The parallelization of actions of the same type based on the ``max_parallel``
option will be consistent for all strategies when using the new planner.

Performance Impact
------------------

The transformer chain executes synchronously within the planner. No
additional RPC calls, database queries, or external service interactions
are required. However, each transformer adds a small computational overhead
during the planning phase. Typically, the computational overhead is
proportional to the number of actions in the solution. The performance cost
of each new transformer should be carefully considered when designing and
coding new transformers to make sure that it scales to the expected number of
actions in the solution (which can be thousands of actions in large-scale
deployments).

Other Deployer Impact
---------------------

New configuration options will be added:

* ``composable_planner`` in group ``watcher_planner`` (defaults to ``None``).
  When set to the class name of a ``ComposablePlanner`` subclass, that planner
  will be used instead of the monolithic planner defined in the strategy
  code. In the medium term, once the composable planner has been proved
  to work properly and has been tested and validated, the composable planner
  will become the default. The old monolithic planners will then be deprecated
  and removed.

* ``source_host_interleave`` in group ``watcher_action_transformers``
  (defaults to ``True``). When set to ``True``, the interleave transformer
  will be enabled. If set to ``False``, the interleave transformer will be
  disabled.

* ``max_parallel`` in group ``watcher_action_transformers``. The default
  value will be set to the same values as the current ``weight`` planner::

      max_parallel = turn_host_to_acpi_s3_state:2,resize:2,stop:2,delete:2,\
        shelve:2,migrate:2,sleep:1,change_nova_service_state:1,nop:1,\
        change_node_power_state:2,volume_migrate:2


Developer Impact
----------------

Once the new composable planner is implemented, any improvement to the planner
will be done following the approach described in this spec. The existing
transformers will not be modified other than to fix existing bugs.

Upgrade Impact
--------------

No migration or configuration change is required on upgrade. The default
``composable_planner = None`` preserves existing behavior.

Implementation
==============

Assignee(s)
-----------

Primary assignee:
  amoralej

Other contributors:
  None

Work Items
----------

Class names below illustrate the proposed interfaces; exact naming may be
refined during implementation.

* Add a new ``BaseActionPlanTransformer`` class that will be the base for
  all the transformers.
* Create the three new transformers: ``weight_order``, ``parallelization``, and
  ``source_host_interleave``.
* Add the new ``ComposablePlanner`` base class implementing the main execution
  flow of the composable planners. This will also include the mechanism to
  get transformer parameters from the strategy.
* Add a new ``DefaultComposablePlanner`` class that implements the proposed
  chain of transformers. This will include the new configuration option to
  select the planner.

Dependencies
============

* The proposed solution is independent of the `Audit Pipeline`_ proposal
  as it will run a planning phase on top of the resulting Action Plans
  of each stage that will use the new planner similarly to a regular Audit.
  A future integration may use transformers after stage-solution merging; that
  will require a new proposal and is out of the scope of this spec.

Testing
=======

Unit, functional, and tempest tests must cover all the changes implemented in
this spec:

* Unit tests for the new transformer methods and classes.
* Functional tests for the new transformers functionality validating the
  end-to-end behavior with the different strategies. The tests will validate
  the effect of the different transformer configuration options on the
  resulting Action Plans.
* At least one of the deployment jobs running tempest in the check and gate
  pipelines will run with the new composable planner.

Documentation Impact
====================

* Developer documentation: the new composable planner and transformers
  architecture and classes will be described in the `Build a new planner`_
  documentation.
* Deployer documentation: the behavior of the new planner, the new
  configuration options, and their default values will be described in the
  `Administration Guide`_.

References
==========

* `Watcher Architecture`_
* `Planner Plugin Development`_
* `Audit Pipeline`_
* `Solution`_
* `Strategy`_
* `Action Plan`_
* `planner`_
* `Build a new planner`_
* `Administration Guide`_

.. _Watcher Architecture:
   https://docs.openstack.org/watcher/latest/architecture.html
.. _Planner Plugin Development:
   https://docs.openstack.org/watcher/latest/contributor/plugin/planner-plugin.html
.. _Audit Pipeline:
   https://blueprints.launchpad.net/watcher/+spec/audit-pipeline
.. _Solution:
   https://docs.openstack.org/watcher/latest/glossary.html#solution
.. _Strategy:
   https://docs.openstack.org/watcher/latest/glossary.html#strategy
.. _Action Plan:
   https://docs.openstack.org/watcher/latest/glossary.html#action-plan
.. _planner:
   https://docs.openstack.org/watcher/latest/glossary.html#watcher-planner
.. _Build a new planner:
   https://docs.openstack.org/watcher/latest/contributor/plugin/planner-plugin.html
.. _Administration Guide:
   https://docs.openstack.org/watcher/latest/admin/index.html


History
=======

.. list-table:: Revisions
   :header-rows: 1

   * - Release Name
     - Description
   * - 2027.1
     - Introduced
