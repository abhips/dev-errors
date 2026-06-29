# APIClient object is not callable

## Category

Django / DRF / Pytest

## Symptom

A test failed with this error:

```text
TypeError: 'APIClient' object is not callable
```

Failing line:

```python
result = authenticated_client(single_workspace_actions_url_v1)
```

## Context

`authenticated_client` is a DRF `APIClient` fixture.

Example fixture:

```python
@pytest.fixture
def authenticated_client(api_client, user) -> APIClient:
    api_client.force_authenticate(user=user)
    return api_client
```

The test attempted to call the client object like a function:

```python
authenticated_client(...)
```

## Root Cause

`APIClient` is not a callable function.

It is a test client object. To make HTTP requests, use its HTTP method helpers:

```python
authenticated_client.get(...)
authenticated_client.post(...)
authenticated_client.patch(...)
authenticated_client.delete(...)
```

Additionally, if the URL fixture is a URL-builder function, it must be called first with the required path parameter.

## Fix

Wrong:

```python
result = authenticated_client(single_workspace_actions_url_v1)
```

Correct:

```python
url = single_workspace_actions_url_v1(workspace.id)
result = authenticated_client.get(url)
```

Full pattern:

```python
url = single_workspace_actions_url_v1(target_workspace.id)

result = authenticated_client.get(url)

assert result.status_code == status.HTTP_200_OK
```

## Prevention Rule

Do not call `APIClient` directly.

Use:

```python
client.get(url)
client.post(url, data)
client.patch(url, data)
client.delete(url)
```

For URL-builder fixtures, resolve the URL first:

```python
url = url_builder(object_id)
response = client.get(url)
```

## Layer

Test / DRF Client / Pytest Fixture

## Related Concepts

- DRF `APIClient`
- Pytest fixtures
- URL-builder fixtures
- HTTP method helpers
- `force_authenticate`

## Tags

#django #drf #pytest #api-client #testing
