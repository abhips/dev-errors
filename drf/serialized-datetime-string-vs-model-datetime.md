# Serialized datetime string compared with model datetime

## Category

Django / DRF / Pytest

## Symptom

A test failed while comparing a datetime value from the API response with a datetime value from the Django model.

```text
AssertionError: assert '2026-06-23T09:59:29.300157Z' == datetime.datetime(2026, 6, 23, 9, 59, 29, 300157, tzinfo=datetime.timezone.utc)
```

The failing assertion was:

```python
assert ws_data["created_at"] == ws.created_at
```

## Context

The API response contained serialized workspace data.

```python
ws_data = result.data["data"]

assert ws_data["id"] == ws.id
assert ws_data["name"] == ws.name
assert ws_data["description"] == ws.description
assert ws_data["creator_id"] == ws.creator_id
assert ws_data["created_at"] == ws.created_at
```

`ws_data["created_at"]` came from the DRF serializer response.

`ws.created_at` came directly from the Django model instance.

## Root Cause

DRF serializes `DateTimeField` values into ISO-8601 strings for JSON responses.

Example:

```text
2026-06-23T09:59:29.300157Z
```

But the Django model field remains a Python `datetime` object.

Example:

```python
datetime.datetime(2026, 6, 23, 9, 59, 29, 300157, tzinfo=datetime.timezone.utc)
```

So the test was comparing different types:

```text
API response value  -> string
Model field value   -> datetime object
```

## Fix

Parse the response datetime string before comparing it with the model datetime.

```python
from django.utils.dateparse import parse_datetime
```

Correct assertion:

```python
assert parse_datetime(ws_data["created_at"]) == ws.created_at
```

For multiple datetime fields:

```python
assert parse_datetime(ws_data["created_at"]) == ws.created_at
assert parse_datetime(ws_data["updated_at"]) == ws.updated_at
```

For nullable datetime fields:

```python
assert ws_data["deleted_at"] is None
```

Or, if it may have a value:

```python
if ws_data["deleted_at"] is not None:
    assert parse_datetime(ws_data["deleted_at"]) == ws.deleted_at
```

## Prevention Rule

Do not directly compare serialized API datetime strings with Django model datetime objects.

Convert one side first.

Preferred test pattern:

```python
assert parse_datetime(response_datetime) == model_datetime
```

## Layer

Serializer / Test / API Response

## Related Concepts

* DRF `DateTimeField`
* JSON serialization
* ISO-8601 datetime format
* Django `parse_datetime`
* timezone-aware datetime values
* API response testing

## Tags

#django #drf #pytest #serializer #datetime #api-response
