=========
Changelog
=========

0.4.0 (unreleased)
------------------

First release since 0.3.0 (2017). Highlights:

* Test data is created with ``model_bakery`` (``model_mommy`` is gone) once per
  class in ``setUpClass``, which makes the tests much faster.
* Every modeladmin runs in its own subtest.
* New options: ``only_apps``, ``only_modeladmins`` (replaces ``only_models``),
  ``strict_mode``, ``baker_field_generators``, ``max_filter_choices`` and
  modeladmin sharding (``num_shards`` / ``shard_index``).
* ``list_filter`` choices are tested in changelist views; ``change_post``
  generates POST data from the model instance.
* Read-only changelist views, ``search_help_text`` and the Django 5 site header
  are handled correctly; ``assertHeader`` can be overridden.
* A model that fails to create now logs the real error.
* Tested with Django 5.2 on Python 3.14; the CI matrix covers Django 4.0 to
  5.1. Requires ``model_bakery`` and ``assert_element``.

0.3.0 (2017-01-03)
------------------

* Last release from the original repository.
