# Configuration

Configuration is how a model learns _where_ its documents live: which [TinyDB][tinydb.database.TinyDB] database, and which table within it. `tinydantic` takes both as class keyword arguments — the same shape as SQLModel's `class Hero(SQLModel, table=True)`. This page covers the six config keys, how the table name is derived, how config flows through subclassing, late binding with `bind()`, the errors you can hit, and — in a closing design note — why this config deliberately lives outside Pydantic's `model_config`.

```pycon
>>> from tinydb import TinyDB
>>> from tinydb.storages import MemoryStorage
>>> from tinydantic import TinydanticModel
>>> db = TinyDB(storage=MemoryStorage)

```

## Class keyword arguments

A model is configured with keyword arguments on the class statement: `database=` (a TinyDB instance), `table_name=` (a string), `validate_writes=` (a bool), `shadowed_fields=` (a tuple of names), `constraints=` (a tuple of [UniqueConstraint][tinydantic.UniqueConstraint]s), and `use_revision=` (a bool).

```pycon
>>> class User(TinydanticModel, database=db, table_name="users"):
...     name: str
>>> User(name="Alice").insert()
User(id=1, name='Alice')

```

## `validate_writes`

`validate_writes=` (default `True`) controls tinydantic's write-boundary re-validation: whole-model writes (`insert()`, `save()`, `replace()`, `upsert()`) validate their serialized payload before it reaches storage, and `update()`/`update_many()` validate each matched document's merged result — so a document that would fail its next read is never written (see the [CRUD tour](crud.md)).

Set it to `False` when per-document validation cost matters more than the guarantee — the intended use case is performance-critical bulk writes:

```pycon
>>> class Metric(TinydanticModel, database=db, validate_writes=False):
...     value: int

```

With `validate_writes=False`, writes behave as plain serialization: mapping values passed to `update()` are still validated per field, but nothing re-checks whole documents, so corrupted instances or transform output can reach storage and surface as [pydantic.ValidationError][pydantic_core.ValidationError] on a later read.

Attribute-assignment validation is separate — it is pydantic's own `validate_assignment` (on by default for tinydantic models), and a subclass opts out through its `model_config`, not through tinydantic config:

```pycon
>>> from pydantic import ConfigDict
>>> class Loose(TinydanticModel, database=db):
...     model_config = ConfigDict(validate_assignment=False)
...     value: int

```

## `shadowed_fields`

A field whose name collides with an existing class attribute — a tinydantic method (`search`, `count`, ...), a pydantic method (`copy`, `json`, ...), or one of your own mixin methods — would break the `Model.field` query shorthand silently, so tinydantic refuses the class definition with [ShadowedFieldError][tinydantic.ShadowedFieldError]. `shadowed_fields=` is the explicit opt-out for when you need such a field anyway (for example, a table shared with another tool that writes a `search` key). Listed fields work everywhere except the `Model.field` shorthand; query them by name with [field()][tinydantic.field] — `field(Command, "search")` — see the [queries guide](queries.md#sharp-edge-fields-that-shadow-query-methods) for the full walkthrough:

```pycon
>>> class Command(TinydanticModel, database=db, shadowed_fields=("search",)):
...     name: str
...     search: str

```

Like the other keys, `shadowed_fields` is inherited: subclasses of `Command` do not re-declare it.

> [!NOTE]
>
> The flat method namespace means a future tinydantic release that adds a new model method may newly shadow one of your fields — the class definition will then fail loudly at upgrade time, and the fix is this same one-line opt-out (or a rename).

## `constraints`

`constraints=` declares uniqueness across a _combination_ of fields, or uniqueness under a normalizing key — the cases the field-level [Unique()][tinydantic.Unique] marker cannot express. Each entry is a [UniqueConstraint][tinydantic.UniqueConstraint]; see [Models](models.md#unique-fields) for the semantics and the cost.

```pycon
>>> from tinydantic import UniqueConstraint
>>> class Membership(
...     TinydanticModel,
...     database=db,
...     table_name="memberships",
...     constraints=(UniqueConstraint("org", "email"),),
... ):
...     org: str
...     email: str
>>> _ = Membership(org="acme", email="a@example.com").insert()
>>> Membership(org="acme", email="a@example.com").insert()
Traceback (most recent call last):
    ...
tinydantic._errors.UniqueConstraintError: Values ('acme', 'a@example.com') for unique fields ('org', 'email') already exist in table 'memberships' (model 'Membership') — held by document 1.

```

Unlike `use_revision`, `constraints` **can** be bound late: it adds no field, so nothing about the class shape depends on it.

## `use_revision`

`use_revision=True` opts a model into optimistic concurrency. The model gains a `revision_id` token that every write rotates and that `save()`, `replace()`, and `delete()` check — see [Concurrency](concurrency.md#optimistic-concurrency-use_revision) for the full protocol and the `ETag` recipe.

```pycon
>>> class Page(
...     TinydanticModel,
...     database=db,
...     table_name="pages",
...     use_revision=True,
... ):
...     title: str
>>> page = Page(title="Home").insert()
>>> page.revision_id is not None
True

```

**This is the one key `bind()` cannot set.** The opt-in adds a field, and pydantic builds a model's field set when the class statement executes — so the decision has to be made there, in the class keywords, and not afterwards. A model that declares its own `revision_id` while opting in is refused at class definition with [RevisionFieldError][tinydantic.RevisionFieldError].

## Table-name derivation

`table_name=` is optional. When you omit it, the table name is derived from the class name converted to `snake_case` via [pydantic.alias_generators.to_snake][] — so `AdminUser` stores its documents in a table named `admin_user`:

```pycon
>>> class AdminUser(TinydanticModel, database=db):
...     name: str
>>> AdminUser(name="root").insert()
AdminUser(id=1, name='root')
>>> AdminUser.get_table().name
'admin_user'

```

## Configuration inheritance

Config keys are resolved by walking the class's [MRO](https://docs.python.org/3/glossary.html#term-method-resolution-order): each key is looked up on the class itself first, then its bases, and the first class that sets it wins. A subclass therefore inherits its parent's config and can override any single key while leaving the rest intact.

Here `Base` is bound to `db` with an explicit table name. `Child` sets only `table_name` — it inherits `database` from `Base`:

```pycon
>>> class Base(TinydanticModel, database=db, table_name="base_table"):
...     a: int
>>> class Child(Base, table_name="child_table"):
...     b: int
>>> Child.get_database() is db
True
>>> Child.get_table().name
'child_table'

```

Each class stores only the keys explicitly set on it, so overriding a key on a child never mutates the parent:

```pycon
>>> Base.get_table().name
'base_table'

```

## Late binding with `bind()`

Sometimes no `TinyDB` instance exists when the class is defined — a common case in tests and application factories, where the database is created at startup. Define the model with no `database=`, then attach one later with [bind()][tinydantic.TinydanticModel.bind]:

```pycon
>>> class Product(TinydanticModel, table_name="products"):
...     sku: str
>>> Product.bind(database=db)
>>> Product(sku="ABC-123").insert()
Product(id=1, sku='ABC-123')

```

`bind()` updates only the keys you pass, leaving the others (including inherited ones) untouched, and binding a subclass never affects its parents. Five of the six configuration keys can be bound late — `database=`, `table_name=`, `validate_writes=`, `shadowed_fields=`, and `constraints=`. [use_revision](#use_revision) is the exception, for a structural reason: it adds a field, and pydantic collects a model's fields when the class is built.

### Undo it with `unbind()`

[unbind()][tinydantic.TinydanticModel.unbind] is the inverse, built for test fixtures that attach a database in setup and must detach it in teardown. Pass key names to remove specific settings, or nothing to remove all settings this class set that `bind()` accepts. The class-only `use_revision` setting survives a database change. Explicitly passing `"use_revision"` raises `ValueError` before any setting changes.

```pycon
>>> Product.unbind("database")
>>> Product.get_database()
Traceback (most recent call last):
  ...
tinydantic._errors.DatabaseNotBoundError: ...

```

In a pytest fixture, the pair looks like this (the `yield` runs the test between them):

```python
@pytest.fixture
def bound_product(tmp_path):
    Product.bind(database=TinyDB(tmp_path / "test.json"))
    yield Product
    Product.unbind("database")
```

`unbind()` removes only settings made on the class itself — a value inherited from a base class resurfaces, exactly as `bind()` on a subclass never affects its parents. Unbinding a key the class never set is a no-op, and an unknown key name raises `ValueError`.

## `DatabaseNotBoundError`

Any table operation on a model that has no database anywhere in its class hierarchy raises [DatabaseNotBoundError][tinydantic.DatabaseNotBoundError]. The message points at both ways to fix it:

```pycon
>>> class Orphan(TinydanticModel):
...     value: int
>>> Orphan.all()
Traceback (most recent call last):
  ...
tinydantic._errors.DatabaseNotBoundError: No database is bound to 'Orphan'. Pass database=<TinyDB instance> as a class keyword when defining the model, or call Orphan.bind(database=...) before using it.

```

## `AmbiguousConfigError`

MRO lookup gives a single, unambiguous answer when config comes down _one_ inheritance chain. The one case where it could not is a diamond: a class inheriting from two _unrelated_ bases that each set the same key to different values. Rather than silently pick one, `tinydantic` raises [AmbiguousConfigError][tinydantic.AmbiguousConfigError] at class-definition time.

```pycon
>>> other_db = TinyDB(storage=MemoryStorage)
>>> class FromMain(TinydanticModel, database=db):
...     pass
>>> class FromOther(TinydanticModel, database=other_db):
...     pass
>>> class Combined(FromMain, FromOther):
...     value: int
Traceback (most recent call last):
  ...
tinydantic._errors.AmbiguousConfigError: 'Combined' inherits conflicting values for tinydantic config key 'database' from unrelated base classes 'FromMain' and 'FromOther'. Set database= explicitly on 'Combined' to resolve the ambiguity.

```

Setting the key explicitly on the new class resolves the conflict — the class's own value wins, and no lookup ambiguity remains:

```pycon
>>> class Combined(FromMain, FromOther, database=db):
...     value: int
>>> Combined.get_database() is db
True

```

## Design notes: why config is not in `model_config`

`tinydantic` stores its config in a per-class `__tinydantic_config__` attribute and resolves it by walking the MRO — deliberately _not_ in Pydantic's [model_config][pydantic.BaseModel.model_config]. The reason is a mismatch in ordering semantics.

Pydantic merges `model_config` across multiple base classes in "last wins" order — the _opposite_ of Python's MRO ([pydantic#9992](https://github.com/pydantic/pydantic/issues/9992)). Community fixes were rejected as breaking changes, and the behavior may yet change in Pydantic v3. Storing `tinydantic`'s keys there would inherit those surprising semantics, risk future key collisions with Pydantic's own [ConfigDict][pydantic.ConfigDict], and couple binding resolution to behavior Pydantic itself may flip.

Using a separate attribute with plain MRO lookup sidesteps all three problems. There is no scenario where "our order versus Pydantic's order" silently matters: a single inheritance chain resolves identically under both orderings, and the only case where they _could_ disagree — two unrelated bases with conflicting values — is turned into a loud `AmbiguousConfigError` rather than a quiet guess. This matches the rationale documented in the `tinydantic._config` module docstring, and is written up for a Pydantic maintainer on the [Upstream Limitations](../contributing/upstream_limitations.md#model_config-merges-across-bases-in-last-wins-order-not-mro) page.

> [!NOTE]
>
> `tinydantic` keeps one legitimate key in `model_config`: `protected_namespaces=("tinydantic_", "model_validate", "model_dump")`. The first entry reserves the `tinydantic_` prefix so future methods cannot collide with your field names; the other two restate Pydantic's own default, which setting the key would otherwise replace. That is a genuine Pydantic setting, so it belongs there — see [Upstream Limitations](../contributing/upstream_limitations.md#protected_namespaces-replaces-the-default-instead-of-extending-it).

## Where next

- [Storage](storage.md) — the TinyDB backends you can bind a model to.
- [CRUD tour](crud.md) — the read and write methods that use this configuration.
