# Service layer translates lower-level exceptions to domain errors

## Category

Django / Service Layer / Error Handling

## Symptom

A service function attempted to catch and translate lower-level errors, but the wrong exception type was used.

```python
def get_workspace_details_for_user(
    *, user: AbstractBaseUser, workspace_id: int
):
    try:
        return workspace_get_for_user(user=user, workspace_id=workspace_id)
    except NotFound as exc:
        raise WorkspaceNotFoundError() from exc
    except DatabaseError as exc:
        raise WorkspaceReadError(workspace_id=workspace_id) from exc
```

This caused confusion because `NotFound` is a DRF/API exception, not the lower-level error raised by the repository/query layer.

## Context

The project follows this rule:

```text
Repository:
    Performs data access only.
    Does not catch or translate errors.

Service:
    Catches lower-level Django/database errors.
    Translates them into domain/application errors.

View:
    Receives only domain/application errors.
```

The repository function may raise Django/database exceptions directly.

```python
workspace_get_for_user(
    user=user,
    workspace_id=workspace_id,
)
```

Possible lower-level exceptions include:

```python
ObjectDoesNotExist
MultipleObjectsReturned
DatabaseError
```

## Root Cause

The service was catching the wrong exception.

```python
except NotFound as exc:
```

`NotFound` belongs to DRF. It should not be used inside the service layer.

Since the repository does not translate errors, the service must catch Django/database exceptions directly and translate them into application/domain exceptions.

## Fix

Catch Django exceptions in the service layer.

```python
import logging

from django.contrib.auth.models import AbstractBaseUser
from django.core.exceptions import MultipleObjectsReturned, ObjectDoesNotExist
from django.db import DatabaseError

from workspaces.exceptions import WorkspaceNotFoundError, WorkspaceReadError
from workspaces.repository import workspace_get_for_user

logger = logging.getLogger(__name__)


def get_workspace_details_for_user(
    *,
    user: AbstractBaseUser,
    workspace_id: int,
):
    try:
        return workspace_get_for_user(
            user=user,
            workspace_id=workspace_id,
        )

    except ObjectDoesNotExist as exc:
        raise WorkspaceNotFoundError() from exc

    except MultipleObjectsReturned as exc:
        logger.exception(
            "Multiple workspaces returned while retrieving workspace details.",
            extra={
                "workspace_id": workspace_id,
                "user_id": user.pk,
            },
        )
        raise WorkspaceReadError(workspace_id=workspace_id) from exc

    except DatabaseError as exc:
        logger.exception(
            "Database error while retrieving workspace details.",
            extra={
                "workspace_id": workspace_id,
                "user_id": user.pk,
            },
        )
        raise WorkspaceReadError(workspace_id=workspace_id) from exc
```

## Prevention Rule

Do not catch DRF exceptions in services.

Use this boundary:

```text
Django/database exception
        ↓
Service layer translation
        ↓
Domain/application exception
        ↓
View/API response
```

Correct mapping:

```text
ObjectDoesNotExist      -> WorkspaceNotFoundError
MultipleObjectsReturned -> WorkspaceReadError
DatabaseError           -> WorkspaceReadError
```

Incorrect mapping:

```text
NotFound -> WorkspaceNotFoundError
```

`NotFound` is already an API-level exception and should not be part of service-layer translation.

## Layer

Service / Repository / Error Handling

## Related Concepts

* Service layer
* Repository layer
* Exception translation
* Django `ObjectDoesNotExist`
* Django `MultipleObjectsReturned`
* Django `DatabaseError`
* DRF `NotFound`
* Domain exceptions

## Tags

#django #drf #service-layer #repository #exceptions #error-handling
