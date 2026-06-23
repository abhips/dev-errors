# Valid URL but API returns 500

## Category

Django / DRF / Debugging

## Symptom

The test URL was correct, but the API returned a 500 response.

```python
url = "/api/v1/workspaces/1/"
response = authenticated_client.get(url)

assert response.status_code == status.HTTP_200_OK
```

Actual result:

```text
500 Internal Server Error
```

Response body:

```json
{
  "message": "Internal server error.",
  "data": null,
  "meta": null,
  "errors": {
    "code": "internal_server_error",
    "detail": "An unexpected error occurred."
  }
}
```

## Context

PDB confirmed that the URL was correct.

```text
(Pdb) url
'/api/v1/workspaces/1/'
```

Calling the same URL still returned 500.

```text
(Pdb) authenticated_client.get(url)
<Response status_code=500, "application/json">
```

## Root Cause

The URL was not the problem.

A valid URL can still return 500 if the error happens after URL resolution, usually inside:

* view method signature
* service call
* repository query
* serializer
* exception handling

Possible issues in this case included:

```python
def get(request: Request, workspace_id: int) -> Response:
```

instead of:

```python
def get(self, request: Request, workspace_id: int) -> Response:
```

Another possible issue:

```python
ws = get_workspace_for_user(request.user)
```

instead of:

```python
ws = get_workspace_details_for_user(
    user=request.user,
    workspace_id=workspace_id,
)
```

## Fix

First confirm the URL.

```python
url = single_workspace_actions_url_v1(ws.id)
```

Then debug the view/service path.

Correct view shape:

```python
class SingleWorkspaceView(APIView):
    def get(self, request: Request, workspace_id: int) -> Response:
        ws = get_workspace_details_for_user(
            user=request.user,
            workspace_id=workspace_id,
        )

        read_serializer = WorkspaceReadSerializer(ws)

        return api_response(
            data=read_serializer.data,
            http_status=status.HTTP_200_OK,
        )
```

## Prevention Rule

When a test returns 500, do not assume the URL is wrong.

First classify the failure:

```text
404 -> URL or object lookup issue
301 -> trailing slash / redirect issue
500 -> view/service/repository/serializer/internal error
```

## Layer

View / Service / Debugging

## Related Concepts

* DRF `APIView`
* method signature
* service layer
* internal server error
* PDB debugging

## Tags

#django #drf #debugging #api-view #pytest
