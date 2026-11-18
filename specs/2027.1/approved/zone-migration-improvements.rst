..
 This work is licensed under a Creative Commons Attribution 3.0 Unported
 License.

 http://creativecommons.org/licenses/by/3.0/legalcode

===========================
Zone Migration Improvements
===========================

https://blueprints.launchpad.net/watcher/+spec/zone-migration-improvements

This spec is a set of independent improvements to the ``zone_migration``
strategy. Each is useful on its own for node- and pool-level drains, the
cases the strategy already handles today.

Problem Description
===================

The ``zone_migration`` strategy has some shortcomings that limits draining
hosts and storage today:

* The ``parallel_total``, ``parallel_per_node`` and ``parallel_per_pool``
  counters default to 6 / 2 / 2. For a drain of more than a handful of
  nodes or pools, those caps silently truncate the action plan: the operator
  expects a full drain, gets a partial one, and must re-trigger the audit
  repeatedly.

* ``storage_pools`` requires a source pool. An operator who wants to move
  every volume of a given volume type has to enumerate the pools serving
  that type, and keep the list current as the deployment evolves.

* There is no way to say "only move the volumes attached to the instances I
  am already migrating". The existing ``with_attached_volume`` works in the
  opposite direction: it moves instances attached to volumes being moved.

* Draining a source node does not stop the Nova scheduler from refilling it
  mid-drain, so a maintenance drain can leave instances behind.

Use Cases
----------

* As an operator, I would like the action plan of a host drain to cover
  the whole drain in one run, not a capped slice of it.
* As an operator, I would like to select volumes by type across pools, so I
  can vacate all volumes from a storage backend that is being decommissioned,
  without enumerating the pools serving it.
* As an operator, I want to bulk-retype volumes from a source type to a
  destination type across all pools without enumerating individual pools,
  enabling me to safely retire the source type.
* As an operator, I would like the storage migration limited to the volumes
  attached to the instances I am already migrating, when migrating compute
  and storage together.
* As an operator, I would like the compute service of a node I am draining
  disabled before the migrations, so the scheduler does not schedule new
  instances onto it.

Proposed Change
===============

Unlimited Parallel Counters
---------------------------

The three counters, ``parallel_total``, ``parallel_per_node`` and
``parallel_per_pool``, are deprecated and made unlimited by default:

* Any counter may be set to ``-1``, meaning no cap is applied. The JSON
  schema minimum for each changes from ``0`` to ``-1``, and the
  ``ActionCounter`` implementation treats ``-1`` as infinity in all
  ``is_*_max`` checks.
* All three default to ``-1`` (unlimited), so an audit that does not mention
  them drains fully. The old 6 / 2 / 2 defaults are not carried forward.
* Explicit positive values keep working until the parameters are removed.
  The parameters are marked deprecated in the strategy schema and
  documentation from this release, and will be removed in a future release.

A dedicated section in the ``zone_migration`` strategy documentation will
explain counter semantics, the interaction between the three limits,
guidance for choosing explicit positive values when a cap is desired, and
that the three parameters are deprecated.

Volume Selection by Type
------------------------

``storage_pools`` currently requires a source pool, with an optional source
type to narrow the selection. This spec allows volumes to be selected by
``src_type`` alone: every volume whose ``volume_type`` equals ``src_type``
is a target, in whichever pool it sits, within the scoped storage model.
Supplying both ``src_pool`` and ``src_type`` selects only volumes of that
type in that pool.

The source fields only filter volumes and do not choose the API operation,
so specifying both is allowed. The destination does choose the operation:
``dst_pool`` migrates volumes to that pool while preserving their type,
``dst_type`` retypes volumes and lets Cinder move them if the new type
requires it. A type-only entry must use ``dst_type``, the combination
``{src_type, dst_pool}`` is rejected, because collapsing every volume of a
type, in whichever pool it sits, into one named pool is outside the scope
of this spec.

The valid entry forms are therefore ``{src_pool, dst_pool}``,
``{src_pool, dst_type}`` and ``{src_type, dst_type}``, with ``src_type``
optionally added to the first two to narrow the selection. An entry naming
both destinations is rejected, because Cinder cannot migrate and retype the
same volume at the same time.

Where a volume matches both a pool-anchored and a type-only entry, the
pool-anchored entry wins. A selected volume for which no entry yields a
destination is logged and skipped rather than dropped silently.

The storage scope narrows which pools the strategy sees, so a type-only
entry can be restricted to a subset of pools by excluding others from the
audit template scope.

Attached Only Volumes
---------------------

This spec proposes a new parameter, ``attached_only``, an optional boolean
on a ``storage_pools`` entry, default ``false``. When ``true`` the entry
selects only those volumes attached to an instance ``this audit is migrating``.

If any storage entry enables it, ``compute_nodes`` must contain at least one
entry. Missing or empty compute selection is rejected with HTTP 400 Bad
Request when creating an audit or defining an audit template's
``default_parameters``. If a valid compute selection yields no migrating
instances when the audit runs, the entry selects no volumes.

It composes with ``with_attached_volume``, but setting both is close to
pointless: the instances ``with_attached_volume`` would add are by
definition already targets. The two options read the same information in
opposite directions:

.. list-table:: Two attachment-driven options
   :header-rows: 1

   * -
     - ``with_attached_volume``
     - ``attached_only``
   * - Direction
     - volume to instance
     - instance to volume
   * - Meaning
     - having moved this volume, also move the instance attached to it
     - only move volumes attached to instances already being moved
   * - Effect on the plan
     - ``adds`` instances
     - ``removes`` volumes
   * - Scope
     - top-level, all volumes
     - per ``storage_pools`` entry

In practice, ``with_attached_volume`` is more meaningful when the parallel
counters are capped. Enabling it prioritizes the migrations of the instances
attached to the volumes being migrated, placing them first in the solution. If
the solution cannot migrate every candidate instance because it reaches the
``parallel_total`` or ``parallel_per_node`` limits, the instances attached to
the migrated volumes are processed first, so they are the ones included in the
action plan.

Disable Compute Services
------------------------

This spec proposes a new parameter, ``disable_source_services``, an
optional boolean on a ``compute_nodes`` node-pair entry, default ``false``.
When ``true``, the strategy emits one ``change_nova_service_state`` action per
source node the entry resolves to, ordered before the migrations, with the same
parameters ``host_maintenance`` already uses::

    {'state': 'disabled',
     'disabled_reason': 'watcher_maintenance',
     'resource_name': node.hostname}

Disabling first is the point: it stops the scheduler refilling a node
mid-drain. Nodes already disabled are skipped. Re-enabling stays manual.

``REASON_FOR_MAINTAINING`` currently lives on
``HostMaintenanceBaseStrategy``; it will be renamed to
``MAINTENANCE_REASON`` and moved up to ``BaseStrategy`` so both strategies
can share it.

Disable actions count toward parallel counters: when an entry sets
``disable_source_services``, each emitted ``change_nova_service_state``
action is included in both the ``parallel_total`` counter and the per-node
counter for its source node.

Alternatives
------------

``Keep the parallel counters``. Operators could set large explicit values,
but any finite default keeps the silent-truncation failure mode.

``Keep requiring src_pool``. Operators can enumerate pools, but the
list drifts from the deployment, and retype by type is exactly the Cinder
operation that does not need a pool.

Data Model Impact
-----------------

None.

REST API Impact
---------------

The new parameters are strategy input parameters, validated by the existing
strategy JSON schema mechanism and exposed through the existing audit
template and audit APIs. The ``zone_migration`` strategy version will be bumped
following the methodology described in the
`Update goals and strategies in-place blueprint`_ and no transformation will be
added to the ``upgrades_parameters()`` as the new parameters are additive and
optional. No Watcher API microversion is bumped and the existing schema
validation already returns HTTP 400 for unrecognised or invalid parameter
combinations.

An example request with new parameters::

    {
      "compute_nodes": [
        {"src_node": "compute-a1", "dst_node": "compute-b1",
         "disable_source_services": true}
      ],
      "storage_pools": [
        {"src_type": "ceph-a", "dst_type": "ceph-b", "attached_only": true}
      ]
    }

New invalid combinations include a ``storage_pools`` entry of the form
``{src_type, dst_pool}``, an entry naming both ``dst_pool`` and
``dst_type``, and ``attached_only`` enabled without any ``compute_nodes``
entry.

Security Impact
---------------

None.

Notifications Impact
--------------------

None.

Other End User Impact
---------------------

None.

Performance Impact
------------------

* Volume selection becomes global rather than pool-anchored when a type-only
  entry is used, so it scans every volume in the storage model instead of
  stopping at the named pools.

Other Deployer Impact
---------------------

None.

Developer Impact
----------------

``MAINTENANCE_REASON`` moves from ``HostMaintenanceBaseStrategy`` to
``BaseStrategy``.

Upgrade Impact
--------------

Extending ``zone_migration`` changes its ``parameters_spec``. This spec
depends on the `Update goals and strategies in-place blueprint`_, which
updates the strategy in place during sync without soft-deleting it, so
existing audits and action plans that reference it are not cancelled on
upgrade. Existing audit templates using the original node-pair and
pool-pair entry forms remain valid.

The ``parallel_total``, ``parallel_per_node`` and ``parallel_per_pool``
defaults change from 6, 2 and 2 to ``-1``, so an audit that does not set them
is no longer capped and drains fully in one action plan. Action plans will
be larger than before the upgrade. Audits created before the upgrade,
including continuous audits that keep running after it, are not affected:
their parameters were stored with the defaults applied at creation time.
An audit or audit template that sets any of the three explicitly keeps that
value, and setting all three to 6, 2 and 2 restores the previous behaviour.

Implementation
==============

Assignee(s)
-----------

Primary assignee:
  dviroel

Other contributors:
  None

Work Items
----------

#. Unlimited parallel counters: accept ``-1`` as a special no-cap value on
   ``parallel_total``, ``parallel_per_node``, and ``parallel_per_pool``; set
   all three defaults to ``-1`` and mark all three deprecated.
#. ``disable_source_services`` on node-pair entries: emit
   ``change_nova_service_state`` for the ``src_node`` before the migrations,
   counted toward ``parallel_total`` and ``parallel_per_node``.
#. ``MAINTENANCE_REASON`` rename and move to ``BaseStrategy``.
#. Volume selection by type across pools and destination resolution for
   type-only ``{src_type, dst_type}`` entries, including the
   ``{src_type, dst_pool}`` rejection and pool-anchored-entry precedence.
#. ``attached_only`` filter in ``volumes_migration()``.
#. Strategy schema, unit tests, strategy documentation, and release notes,
   including the deprecation note for the three parallel counters.

Dependencies
============

* ``Update goals and strategies in-place``, proposed by the `Update goals
  and strategies in-place blueprint`_. Without it, extending
  ``zone_migration``'s ``parameters_spec`` soft-deletes and recreates the
  strategy during sync, cancelling any in-flight audits and action plans.

Testing
=======

Unit tests cover the counter semantics (``-1`` as infinity, defaults,
disable actions counted), the ``attached_only`` filter and its compute
selection requirement, the ``{src_type, dst_pool}`` rejection, and the
``disable_source_services`` emission. Tempest scenarios extend the existing
``zone_migration`` coverage in ``watcher-tempest-plugin``.

Documentation Impact
====================

* Rewrite the ``zone_migration`` strategy page sections for the parallel
  counters, including their deprecation and the ``-1`` semantics.
* Document type-only volume selection and the valid entry forms.
* Document the precedence rule when a volume matches both a pool-anchored
  and a type-only entry: the pool-anchored entry wins.
* Contrast ``attached_only`` with ``with_attached_volume`` directly. They
  read the same information in opposite directions and are easy to confuse.
* Document ``disable_source_services`` for node pairs, including that
  re-enabling stays manual.
* Release notes: feature note for the new parameters, deprecation note for
  the three parallel counters covering both their new ``-1`` defaults and
  their planned removal.

References
==========

* `Update goals and strategies in-place blueprint`_

.. _Update goals and strategies in-place blueprint:
   https://blueprints.launchpad.net/watcher/+spec/update-goals-and-strategies-in-place

History
=======

.. list-table:: Revisions
   :header-rows: 1

   * - Release Name
     - Description
   * - 2027.1
     - Introduced
