**********
Change Log
**********
1.0.0rc3 (2026-11-29)
=====================
This is the third release candidate. It is based on aas-core-meta
796ae74 and aas-core-codegen 0.0.27rc7.

The relevant changes are:

* The literals of ``Level`` and ``Extent`` now follow the spelling of
  the Part 2 OpenAPI schema (``deep``, ``core``, ``withoutBlobValue``
  and ``withBlobValue``) instead of the spelling in the book prose.

* The created-at of the administrative information can now be equal
  to its updated-at.

* JSON-able values admit JSON null (``None``) at any depth. An
  optional JSON-able property holding a null counts as absent.

* The results of ``GetSubmodelsValueResult`` and
  ``GetSubmodelElementsValueResult`` are arrays of ValueOnly JSON
  objects instead of a single JSON object.

* Integers are checked against the safe integer range
  [-2^53 + 1, 2^53 - 1]. ``common.is_safe_integer`` replaces
  ``common.try_to_convert_int_to_float``, which is removed.

* The keys of the JSON objects are verified per type, *e.g.*, the keys
  of a ValueOnly result need to be valid ID-shorts.

* The service specification profiles are fixed and completed.

The sources now carry REUSE-compliant copyright and license headers.

1.0.0rc2 (2026-10-29)
=====================
This is the second release candidate. It is based on
aas-core-meta 63cbfd3, where the optional lists in Part 2 are now
allowed to be empty where the Part 2 specification and its OpenAPI
schema allow them to be empty.

The documentation is now published on GitHub Pages instead of
readthedocs.

1.0.0rc1 (2026-10-28)
=====================
This is an initial version ready for first tests.
