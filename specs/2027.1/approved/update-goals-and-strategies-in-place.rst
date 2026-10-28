..
 This work is licensed under a Creative Commons Attribution 3.0 Unported
 License.

 http://creativecommons.org/licenses/by/3.0/legalcode

===============================================================================
Update goals and strategies in-place to prevent Audit cancellation on upgrades
===============================================================================

https://blueprints.launchpad.net/watcher/+spec/update-goals-and-strategies-in-place

During the startup of the ``decision-engine``, Watcher synchronizes the goals
and strategies discovered in the codebase with the database. When the
definition of a goal or a strategy has changed (e.g. its parameters spec or
its display name), Watcher currently creates a new goal/strategy with a new
UUID, soft-deletes the old one, cancels all audits associated with the old
strategy and updates the cancelled audits to point to the new one. As a
consequence, any upgrade that modifies a strategy is disruptive for users.
This spec proposes to update goals and strategies in-place, preserving their
UUIDs and preventing the cancellation of existing audits. To make this safe,
audits will keep a snapshot of their resolved parameters, and strategy
developers will be required to keep strategies backwards compatible.

Problem Description
===================

The ``watcher.decision_engine.sync.Syncer`` runs at ``decision-engine``
startup and compares the goals and strategies discovered in the codebase with
those stored in the database. When a goal or a strategy differs from its
database counterpart (display name, efficacy specification or parameters
spec), the Syncer:

1. Creates a new goal/strategy with a new UUID,
2. Soft-deletes the old one,
3. Cancels all ongoing and pending audits and action plans associated with
   the old strategy,
4. Changes the strategy of the cancelled audits and of the audit templates
   to the new one.

This behavior exists so that audits are always executed with the exact
strategy definition they were created with. However it makes every upgrade
that modifies a goal or a strategy disruptive: pending audits are cancelled
and continuous audits stop being re-executed until they are manually recreated.

Use Cases
----------

* As an end user, I run continuous audits to optimize my cloud on a regular
  basis. I want them to keep running, unmodified, after I upgrade Watcher to
  a version where some strategy definitions changed.
* As an end user, I have pending audits that were created before an upgrade.
  I want them to still be executed after the upgrade.
* As a deployer, I want upgrades of Watcher (or of any out-of-tree strategy
  plugin) to be non-disruptive for the audits of my users.
* As a developer of strategies, I need clear rules and tooling to evolve the
  parameters of a strategy without breaking existing audits.

Proposed Change
===============

The change has four main parts: in-place synchronization of goals and
strategies, a parameters snapshot for audits, an online data migration
mechanism to handle backwards compatible cases and documentation of
the strategy development rules to make sure best practices are followed.

Versioning of Audit Scope schemas is out of scope. Unlike goals and
strategies, the Syncer does not monitor audit scope schemas or cancel
audits when they change, so incompatible scope changes could leave audits
invalid without the disruption this spec addresses. Proper versioning
may be needed later if backwards incompatible scope changes are
introduced in scope definitions; that work is left for a separate effort.

In-place synchronization of goals and strategies
------------------------------------------------

When the Syncer detects that a discovered goal or strategy differs from its
database counterpart, it will update the existing database row in-place,
preserving its id and UUID, instead of recreating it. The goal and strategy
mappings between stale and new objects, the reassignment of audit templates
to new strategy/goal ids, and the cancellation of audits and action plans
due to modified goals or strategies will be removed from the decision-engine
Syncer method.

As audit templates, audits and action plans keep referencing the same
strategy and goal ids, no reassignment is needed anymore.

Scoring engines keep their current synchronization behavior (recreation on
modification) and are out of the scope of this change.

The current handling of goals and strategies that are removed from the
codebase (soft-delete and cancellation of their audits) is unchanged: an
audit whose strategy does not exist anymore cannot be executed.

Parameters snapshot and version marker for audits
--------------------------------------------------

Currently, the parameters of an audit are resolved (merged with the
default values of the strategy schema) at creation time in the API for
audits with a predefined strategy, so the database already stores the
resolved values. However, there is no record of which version of the
strategy the audits were created against. To decouple audits from later
strategy changes, the resolved parameters stored in the audit will be
recorded together with a version marker of the strategy:

* Strategies declare a version marker of their parameters spec: a
  ``version`` field in the dict returned by the ``get_schema()``
  method, bumped by the developer whenever the parameters spec changes.
  The marker makes it possible to detect, for each audit, whether its
  snapshot was taken with an older parameters spec.

* When an audit is created with an explicit strategy, the API will persist
  the version marker of the strategy in a ``strategy_version`` field in the
  ``parameters`` JSON column together with the resolved parameters (user
  values plus default values) at creation or update.

* Once created, the ``parameters`` column of an audit will not be
  modified unless:

  - an online data migration is executed on the existing parameters (see
    the ``Online data migration of audit parameters`` section below). This
    migration **only runs at decision-engine startup** and only rewrites
    the stored parameters when the strategy transformation code reports
    that they are incompatible with the current parameters spec. Audits
    whose snapshot is already compatible with the current spec are left
    untouched.
  - it is modified by a PATCH call to ``/v1/audits/<uuid>`` that updates
    the ``parameters`` path. In that case the value in the request body
    becomes the new parameters set: it replaces the stored snapshot,
    any omitted parameters are resolved to their default values in the
    current strategy spec, and ``strategy_version`` is set to the current
    strategy version. Omitted keys do not retain their previous
    stored values (this is the existing behavior which is preserved).

As the version marker is stored inside the ``parameters`` JSON column
itself, no new database column is required. The parameter validation
will make sure that users cannot set the reserved ``strategy_version``
key in POST or PATCH calls to the audits API. The key is stripped
before the parameters are merged into the strategy input parameters at
execution.

Online data migration of audit parameters
------------------------------------------

Backwards compatibility is the expected behavior: strategy developers should
only make additive changes to their parameters spec (new optional parameters
with default values), so that old snapshots remain valid. In most cases no
migration is needed at all: for example, a new parameter with a default
value is simply added to the strategy spec and used in addition to the
parameters from the database parameters snapshot at execution time. Only
when the existing audits must adopt a change in the default behavior, or
a backwards incompatible change is made, transformation steps must be
added to ``upgrade_parameters()`` to modify the ``parameters`` JSON as
needed.

Each strategy class manages the evolution of its own parameters spec,
whose version is declared in a ``version`` field of the dict returned
by its ``get_schema()`` method, bumped by the developer whenever the
parameters spec changes. All in-tree strategies start at ``"1.0"``.

To migrate the stored parameters of the existing audits,
``BaseStrategy`` is extended with an overridable
``upgrade_parameters()`` method. It extracts the current version from
the ``strategy_version`` marker of the given ``parameters`` dict
(defaulting to ``"1.0"`` for audits created before this change), compares it
with the version declared in the strategy parameters spec using tuple
representations of the versions (e.g.
``oslo_utils.versionutils.convert_version_to_tuple``), and, if versions
differ, it sequentially applies the version-stepped transformations that
bring the parameters up to a compatible version: safely renaming keys,
removing deprecated parameters, applying any other change as coded by
the strategy developer, and stamping the compatible strategy version in
the version marker. It returns the updated parameters and a boolean
flag indicating whether any mutation occurred.

The default ``upgrade_parameters()`` implementation in ``BaseStrategy``
takes care of just one case: parameters without a version marker
(audits created before this change) are stamped with the baseline
``"1.0"`` version::

    def upgrade_parameters(self, parameters):
        changed = False
        if not parameters.get("strategy_version"):
            changed = True
            parameters['strategy_version'] = '1.0'
        return parameters, changed

Strategy subclasses override the method to add their version-stepped
transformations. For example, a strategy that renamed a parameter in its
``"1.4"`` version would implement::

    def upgrade_parameters(self, parameters):
        parameters, changed = super().upgrade_parameters(parameters)
        version_strategy = versionutils.convert_version_to_tuple(
            self.get_schema()["version"])
        version_audit = versionutils.convert_version_to_tuple(
            parameters.get("strategy_version", "1.0"))
        if version_strategy == version_audit:
            return parameters, changed
        if version_audit < (1, 4):
            # 1.0 -> 1.4: "threshold" was renamed to "min_threshold"
            if 'threshold' in parameters:
                parameters['min_threshold'] = parameters.pop('threshold')
                changed = True
            version_audit = (1, 4)
            parameters['strategy_version'] = '1.4'
        return parameters, changed

The online data migration runs in the Syncer at ``decision-engine``
startup: it fetches all the audits in a non-terminal state (PENDING,
ONGOING or SUSPENDED) that reference a strategy, dynamically resolves
the strategy plugin of each audit, and runs ``upgrade_parameters()`` on
its stored ``parameters``. When the method reports changes, the updated
parameters are atomically committed back to the database and an
informational event is logged for each migrated audit. When no change
is detected, the stored parameters are left untouched.

Audits created before this change have no version marker, so they go
through the default ``upgrade_parameters()`` implementation during the
first synchronization after the upgrade.

If an exception is raised while updating the parameters of an audit, the
Syncer will log an error and set the audit state to ``CANCELLED``.

Impact on the audit pipeline feature
------------------------------------

Currently, a new feature adding audit pipeline objects is under development.
It introduces the ``AuditPipeline`` and ``AuditPipelineStage`` objects,
which represent the composition of multiple strategies executed in
sequence. In these new Watcher primitives, each ``AuditPipelineStage``
represents the execution of one strategy and has a ``parameters``
attribute similar to an ``Audit``. The same design principles and
implementation patterns will be implemented for the ``AuditPipelineStage``
elements as for the audits.

Behavior on external unversioned strategies
-------------------------------------------

All the in-tree strategies will be versioned and adapted to the approach
described in this spec, but deployers may maintain their own custom
strategies, which can take some time to version. For those cases, the Syncer
will leave the audits of those strategies untouched at startup and
continuous audits will remain active. Such strategies are detected because
they do not declare a ``version`` field in the dict returned by
``get_schema()``, so the online data migration is skipped for their audits.

The decision-engine ``AuditHandler`` will validate the audit parameters
against the strategy parameters spec before executing the audit, so these
audits keep working as long as the strategy changes are backwards compatible.
If the validation fails, the audit is set to ``FAILED`` and a clear error
message is stored in its ``status_message`` field.

**Note:** Correct functionality of out-of-tree strategies across upgrades is
the responsibility of the strategy authors. An upgrade release note will be
added as part of this spec to document the expected behavior and required
changes. Correct functionality of out-of-tree strategies is not guaranteed.

Data Model Impact
-----------------

No new database columns or migrations are required: the resolved parameters
snapshot and the version marker are stored in the existing ``parameters``
JSON column of the audits table (the marker under a reserved key). The
goals, strategies, audit templates, action plans and scoring engines
tables are unchanged.

Audits created before this change are updated at the decision-engine sync
execution, as described in the Proposed Change section.

REST API Impact
---------------

No new or modified REST API endpoints are required.

The only visible change is that the audit ``parameters`` field includes
the reserved version marker key in responses. As the parameter validation
rejects unknown keys, audit POST or PATCH calls including the version
marker in the ``parameters`` field will fail. The ``parameters_spec``
field in the strategies API endpoints will also show the current version
of the strategy spec.

Given that these new fields do not change the JSON response type and do
not actually provide any functionality to the user other than viewing
the versions, a new microversion will not be created.

Alternatives
------------

* Keep the current recreate-and-cancel behavior: rejected, it is the very
  problem this spec solves.

* Make strategies versioned so that different versions of the same
  strategy can coexist, with the version to execute being defined by the
  ``Audit``: rejected, as it requires a more complex implementation than
  the proposed one, which offers an appropriate balance between
  complexity and the functionality required for the cases actually faced
  during strategy development.

* Online data migrations could be done on audit execution instead of at
  the decision-engine sync start: rejected, as doing them at sync limits
  the migration logic execution to just once at service startup and only
  for the audits in PENDING, ONGOING or SUSPENDED status, instead of on
  each new audit execution.

* Strip strategy spec versions from the strategies and audits API
  endpoints: rejected, as although that information does not provide
  actionable features for Watcher users, it can be useful to understand
  the version that an audit was created from and the current one.

* Automatically version and update ``default_parameters`` in
  AuditTemplates: rejected for this change. AuditTemplates can supply
  strategy parameters through ``default_parameters``. Backwards
  incompatible parameter changes can require updating those values in
  existing AuditTemplates. However, that does not affect the existing
  Audits. For those cases, Watcher will deprecate and announce such changes
  following standard deprecation policies, and Administrators can apply
  the required updates with API PATCH calls. Automatic versioning
  and update of ``default_parameters`` in AuditTemplates is therefore out
  of scope of this spec and the expected behavior will be documented.

Security Impact
---------------

None.

Notifications Impact
--------------------

None.

Other End User Impact
---------------------

Users will observe that their audits are no longer cancelled when Watcher or
a strategy plugin is upgraded.

Performance Impact
------------------

The Syncer already lists audits with eager loading today; the in-place
update replaces the current remapping and cancellation work with comparable
database operations. The online data migration fetches the audits that may
still be executed at every ``decision-engine`` startup, but the version
comparison runs in memory and only the audits whose parameters actually
changed are written back to the database.

Other Deployer Impact
---------------------

None. No new configuration options are introduced and the new behavior
takes effect after upgrade without any explicit action.

Developer Impact
----------------

The required patterns for strategy developers are:

* Parameters spec changes must be backwards compatible whenever possible.
* The ``version`` field of the parameters spec must be bumped whenever
  the parameters spec changes.
* If the change is additive only, it will require at least a default value
  to be set. No migration hook is required, but a version bump is.
* If the change is not backwards compatible (e.g. removing or renaming a
  parameter), the corresponding transformation steps must be added to the
  ``upgrade_parameters()`` method.
* Backwards incompatible changes must be announced and deprecated following
  standard deprecation policies in OpenStack.

These patterns will be documented in the Watcher documentation.

Upgrade Impact
--------------

No database migration is required. Audits created before the upgrade get
their version marker added as described in the Data Model Impact section.
After the upgrade, upgrades of Watcher or strategy plugins no longer cancel
audits.

Implementation
==============

Assignee(s)
-----------

Primary assignee:
  amoralej

Work Items
----------

``Step 1: Version strategies spec``

* Add a ``version`` field, set to ``"1.0"``, to the parameters spec
  (the dict returned by ``get_schema()``) of all in-tree strategies.
* Store the strategy version marker in the audit ``parameters`` JSON
  column at audit creation, together with the resolved parameters.
* Load the parameters snapshot at audit execution: strip the reserved
  version marker key and fill in the default values of the parameters
  missing from the snapshot.
* Re-validate and re-resolve the audit parameters on PATCH calls, and
  reject the version marker key in POST and PATCH requests.

``Step 2: Implement online data migration``

* Implement the ``upgrade_parameters()`` method in ``BaseStrategy``:
  version extraction and comparison, version-stepped transformations,
  and stamping of the strategy version (the baseline ``"1.0"`` for the
  parameters without a version marker).

``Step 3: Modify strategies update behavior on Syncer``

* Update the decision-engine Syncer to update goals and strategies
  in-place instead of recreating them, removing the remapping and the
  cancellation of audits and action plans.
* For the PENDING, ONGOING and SUSPENDED audits, the Syncer should run
  ``upgrade_parameters()`` and atomically commit the updated
  ``parameters`` back to the database when changes are detected. Audits
  referencing a strategy that does not declare a ``version`` field are
  skipped.
* Validate the audit parameters against the current strategy parameters
  spec before executing an audit and set the audit to ``FAILED`` with a
  clear ``status_message`` when validation fails.
* Extend the same design to the ``AuditPipelineStage`` elements of the
  audit pipeline feature.
* Document the coding patterns for strategy developers and add the
  corresponding release notes.

Dependencies
============

None.

Testing
=======

* Unit and functional tests are sufficient to validate both the behavior of
  each isolated method and the integrated feature.

* Similar to the existing version checks for objects based on hash
  comparison, a unit test will be added to validate that any change in the
  spec of a strategy is accompanied by a version bump.

* A functional test will validate the whole upgrade scenario:

  #. Run the decision-engine synchronization once to seed the goals and
     strategies into the database, and create a continuous audit with the
     ``dummy`` strategy.
  #. Simulate the strategy change of a new Watcher release: the test
     carries a patched version of the ``dummy`` strategy (bumped
     ``version`` field, changed parameters spec and
     ``upgrade_parameters()`` implementation), which replaces the original
     one in the strategy discovery for the test.
  #. Restart the decision-engine service: as the functional tests run
     in-process, the test re-runs the startup code path (the ``Syncer``
     synchronization), which is what the ``watcher-decision-engine``
     command does at startup, with the database state created in the
     previous steps persisting across the restart.
  #. Verify that the audit is still active (not cancelled), that the
     ``dummy`` strategy kept its id and UUID, and that the audit
     ``parameters`` were migrated and stamped with the new version.

* Existing tests asserting the current recreate-and-cancel behavior will be
  updated.

* No new tempest tests are required as the only API-visible change is the
  additional reserved key in the audit parameters.

Documentation Impact
====================

The coding patterns for strategy developers (backwards compatible
parameters spec changes, the ``version`` field of the parameters spec
and the ``upgrade_parameters()`` method) need to be documented in the
Watcher documentation for strategy developers. A release note should
mention that audits are no longer cancelled on upgrades.

References
==========

* Blueprint:

  https://blueprints.launchpad.net/watcher/+spec/update-goals-and-strategies-in-place

* Audit pipeline feature:

  https://blueprints.launchpad.net/watcher/+spec/audit-pipeline

History
=======

.. list-table:: Revisions
   :header-rows: 1

   * - Release Name
     - Description
   * - 2027.1
     - Introduced
