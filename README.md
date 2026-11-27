# synthetic-data

[![PyPI version](https://img.shields.io/pypi/v/trysac-synthetic-data)](https://pypi.org/project/trysac-synthetic-data/)
[![License: MIT](https://img.shields.io/pypi/l/trysac-synthetic-data)](LICENSE)
[![CI](https://github.com/Trysac/u075-synthetic-data/actions/workflows/ci.yml/badge.svg)](https://github.com/Trysac/u075-synthetic-data/actions/workflows/ci.yml)

Seeded synthetic tabular data from a declarative schema: ten column types, uniqueness, nullability, foreign keys across tables and CSV or JSONL export

## Problem

Tests, demos and local development often need realistic tables, but copying production data leaks
personal information and hand-written fixtures do not respect keys or uniqueness across tables.
Ad-hoc `random` scripts drift between runs and break when a table is added. This package validates a
declarative schema (ten column types: int, float, bool, choice, sequence, date, datetime, name,
email and foreign key) with options for uniqueness and nullability, then generates every table
deterministically from a seed, in foreign-key order, and exports the rows as CSV or JSON Lines. The
names and emails come from small built-in word lists: the output is plausible test data, not a
statistical model of any real dataset, and it is capped at one million rows per schema.

## Install

```sh
pip install trysac-synthetic-data
# or
uv add trysac-synthetic-data
```

Requires Python 3.10 or newer. No runtime dependencies.

## Usage

```python
import io

from synthetic_data import SchemaError, generate, to_csv, validate_schema

schema = validate_schema(
    {
        "tables": {
            "customers": {
                "rows": 5,
                "columns": {
                    "id": {"type": "int", "min": 1, "max": 5, "unique": True},
                    "email": {"type": "email", "unique": True},
                    "tier": {"type": "choice", "values": ["free", "pro"], "weights": [3, 1]},
                },
            },
            "orders": {
                "rows": 20,
                "columns": {
                    "id": {"type": "sequence", "template": "INV-{seq:05d}"},
                    "customer_id": {"type": "fk", "table": "customers", "column": "id"},
                    "total": {"type": "float", "min": 1, "max": 100, "decimals": 2},
                },
            },
        }
    }
)
data = generate(schema, seed=42)
print(",".join(f"{name}={len(rows)}" for name, rows in data.items()))  # customers=5,orders=20
print(data["orders"][0]["id"])  # INV-00001

customer_ids = {row["id"] for row in data["customers"]}
print(all(row["customer_id"] in customer_ids for row in data["orders"]))  # True
print(generate(schema, seed=42) == data)  # True

out = io.StringIO()
to_csv(data["customers"], out)
print(out.getvalue().splitlines()[0])  # id,email,tier

try:
    validate_schema({"tables": {"t": {"rows": 1, "columns": {"x": {"type": "uuid"}}}}})
except SchemaError as exc:
    print(exc.code)  # invalid_schema
```

## Documentation

- [Architecture](docs/ARCHITECTURE.md) and [decisions](docs/decisions/)
- [Testing](docs/TESTING.md) and [security](docs/SECURITY.md)
- [Project record](docs/PROJECT.md) and [stack](docs/STACK.md)
- [Changelog](CHANGELOG.md) and [contributing guide](CONTRIBUTING.md)

## License

[MIT](LICENSE) (c) 2026 Miguel Gomez
