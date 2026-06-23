# Reverse URL with path kwargs

## Category

Django / Pytest / URL

## Symptom

A URL fixture was created for a route that required a path parameter.

```python
@pytest.fixture
def single_workspace_actions_url_v1() -> str:
    return reverse("workspaces-v1:single-workspace-actions")
```

The URL pattern expected `workspace_id`:

```python
path(
    "<int:workspace_id>/",
    SingleWorkspaceView.as_view(),
    name="single-workspace-actions",
)
```

## Context

The test tried to manually replace the path converter:

```python
url = single_workspace_actions_url_v1.replace("<int:workspace_id>", ws.pk)
```

## Root Cause

`reverse()` cannot resolve a URL pattern with path parameters unless the required `kwargs` are provided.

Also, Django path converters such as `<int:workspace_id>` are not meant to be manually replaced in tests.

## Fix

Use a URL-builder fixture.

```python
@pytest.fixture
def single_workspace_actions_url_v1():
    def _url(workspace_id: int) -> str:
        return reverse(
            "workspaces-v1:single-workspace-actions",
            kwargs={"workspace_id": workspace_id},
        )

    return _url
```

Use it in the test:

```python
url = single_workspace_actions_url_v1(ws.id)
response = authenticated_client.get(url)
```

## Prevention Rule

Do not manually build or mutate Django URLs in tests when a named route exists.

Always use `reverse()` with `kwargs` for path parameters.

## Layer

URL / Test

## Related Concepts

* Django `reverse()`
* URL path converters
* Pytest fixtures
* URL-builder fixtures

## Tags

#django #pytest #url #reverse
