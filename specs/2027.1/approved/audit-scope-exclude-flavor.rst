..
 This work is licensed under a Creative Commons Attribution 3.0 Unported
 License.

 http://creativecommons.org/licenses/by/3.0/legalcode

================================================
Exclude instances from the audit scope by flavor
================================================

https://blueprints.launchpad.net/watcher/+spec/audit-scope-exclude-flavor

Allow operators to exclude instances from the compute audit scope by flavor
name or flavor extra specs, to keep instances such as GPU or very large ones
out of optimization.

Problem Description
===================

Live migration of some instances, such as GPU / PCI passthrough or very
large ones, often fails or is too disruptive. These instances are identified
by their flavor, but the compute audit scope cannot exclude by flavor. A list
of instance UUIDs goes stale, and excluding hosts or aggregates only helps
when these instances run on dedicated hosts.

Use Cases
----------

As an operator, I want audits to be able to avoid migrating instances of
given flavors, including instances created after the audit template, without
listing them one by one.


Proposed Change
===============

Add two keys to the ``exclude`` section of the compute scope::

  [{"compute": [{"exclude": [
      {"flavors": [{"name": "gpu.large"}]},
      {"flavor_extra_specs": [{"key": "pci_passthrough:alias"},
                              {"key": "hw:cpu_policy",
                               "value": "dedicated"}]}
  ]}]}]

* ``flavors``: exclude instances whose flavor name is one of the given names
  (exact match).
* ``flavor_extra_specs``: exclude instances whose flavor has the given key,
  and the given value if one is set.

Matching instances are marked ``watcher_exclude``, like the existing
instance exclusions, so no strategy changes.

The data model gets a new ``flavor_name`` field on ``Instance``, filled from
the flavor embedded in the server by Nova (``original_name``, microversion
2.47; Watcher requires 2.56) and from instance notifications on resize.

Flavor extra specs are only collected when
``[compute_model] enable_extended_attributes`` is enabled. An exclusion
that cannot be applied must not be ignored, since that would let audits
migrate instances the operator meant to exclude:

* When the option is disabled, the API rejects with HTTP 400 any request
  that would run an audit with a ``flavor_extra_specs`` exclusion: creating
  an audit template with such a scope, creating an audit from such a
  template, and triggering such an EVENT audit through the webhook API.
* A CONTINUOUS audit keeps running after it was created, so the option can
  be disabled between two runs. The decision engine then fails the audit
  with an error instead of skipping the exclusion.

To make ``flavor_extra_specs`` usable out of the box, the default of
``enable_extended_attributes`` changes to ``True`` and the option is
deprecated for removal: API behavior should not depend on a configuration
option. Deployers can still disable it until it is removed.

Alternatives
------------

* Pattern matching on names (e.g. ``gpu.*``): out of scope here, to keep
  exact matching like the other exclusions; it can be added later as an
  extension without breaking exact names.
* Matching by flavor ID: since compute API microversion 2.47 Nova no
  longer returns the flavor ID in the server, so it would need an extra
  ID to name lookup through the Nova flavor API. Flavor names are unique
  in Nova, so names are enough.

Data Model Impact
-----------------

New ``flavor_name`` field on the in-memory compute model ``Instance``. No
database change. Not exposed in ``GET /v1/data_model``.

REST API Impact
---------------

The audit template ``scope`` accepts ``flavors`` (items with a required
``name``) and ``flavor_extra_specs`` (items with a required ``key`` and an
optional ``value``), all strings, with ``additionalProperties: false``.
When ``[compute_model] enable_extended_attributes`` is disabled, creating
an audit template that uses ``flavor_extra_specs``, creating an audit from
such a template, and triggering such an EVENT audit through the webhook API
return HTTP 400. Scopes are not versioned, so no microversion is proposed.

Security Impact
---------------

None.

Notifications Impact
--------------------

None.

Other End User Impact
---------------------

None. The scope is passed through by python-watcherclient.

Performance Impact
------------------

Negligible.

Other Deployer Impact
---------------------

``[compute_model] enable_extended_attributes`` controls whether the
decision engine stores flavor extra specs (and the pinned availability zone)
of each instance in the compute model. Nova returns the extra specs in the
server's embedded flavor, so enabling it adds no API call, only memory.
``flavor_extra_specs`` exclusion needs it, because without the extra specs
in the model the filter cannot match any instance.

Its default changes to ``True`` and the option is deprecated for removal.
The API and the decision engine must use the same value.

Developer Impact
----------------

None.

Upgrade Impact
--------------

Existing scopes are unchanged. Deployments that do not set
``enable_extended_attributes`` start collecting flavor extra specs and the
pinned availability zone after the upgrade; no strategy uses them today, and
they are also returned by ``GET /v1/data_model`` from microversion 1.6. A
deprecation warning is logged when the option is set.

Implementation
==============

Assignee(s)
-----------

Primary assignee:
  aydin381

Other contributors:
  None

Work Items
----------

* ``flavor_name`` in the compute data model.
* ``flavors`` and ``flavor_extra_specs`` scope exclusions, with API and
  decision engine checks of ``enable_extended_attributes``.
* Change the ``enable_extended_attributes`` default to ``True`` and
  deprecate the option (separate change).
* Documentation and functional tests.


Dependencies
============

None.


Testing
=======

Unit tests, and functional tests that run an audit on an emulated
multi-host cloud and check that instances of excluded flavors get no migrate
action. No tempest test.


Documentation Impact
====================

Audit scope documentation, api-ref and a release note.


References
==========

* https://bugs.launchpad.net/watcher/+bug/2174411


History
=======

.. list-table:: Revisions
   :header-rows: 1

   * - Release Name
     - Description
   * - 2027.1
     - Introduced
