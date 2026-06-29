# Repository Leaks ORM Filter API

## Category

Django / DRF 

## Symptom

What failed?

```text
Repository function accepts *args and **kwargs and forwards them directly into .filter().
Callers can pass raw Q objects or model field lookups, causing the repository to expose ORM details.
```

## Context

Where did it happen?

```python
def filter_workspace_memberships(*args, **kwargs):
    return WorkspaceMembership.objects.filter(*args, **kwargs)
```

## Root Cause

The repository has no explicit contract.

Instead of exposing a domain-specific function, it exposes Django ORM filtering directly. This makes callers depend on model field names, `Q` objects, and query structure outside the repository layer.

## Fix

What fixed it?

```python
def filter_workspace_memberships(
    *,
    workspace_id: int | None = None,
    member_id: int | None = None,
    role: str | None = None,
):
    queryset = WorkspaceMembership.objects.select_related(
        "workspace",
        "member",
    )

    if workspace_id is not None:
        queryset = queryset.filter(workspace_id=workspace_id)

    if member_id is not None:
        queryset = queryset.filter(member_id=member_id)

    if role is not None:
        queryset = queryset.filter(role=role)

    return queryset
```

## Prevention Rule

Repository functions should expose typed, domain-specific parameters.

Do not pass raw `*args`, `**kwargs`, `Q` objects, or arbitrary field lookups through repository APIs unless the function is intentionally a low-level query escape hatch.

## Layer

Repository

## Related Concepts

* Repository abstraction
* Django ORM filtering
* Explicit function contracts
* Query encapsulation
* Leaky abstraction

## Tags

#django #drf #repository #orm #queryset
