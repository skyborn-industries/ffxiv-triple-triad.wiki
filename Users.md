## Get User

Retrieve a user's collection data by their Discord user ID. This data will be unavailable if the user has their card collection set to private.

```
GET https://triad.raelys.com/api/users/:id
```

#### Example

```
GET https://triad.raelys.com/api/users/123217741707476995
```

```json
{
    "cards": {
        "owned": 248,
        "missing": 4,
        "total": 252,
        "completion": "98%",
        "ids": [243, 245, 249, 252],
        "random_missing": [
          ...
        ]
    },
    "npcs": {
        "defeated": 85,
        "undefeated": 0,
        "total": 85,
        "completion": "100%"
    }
}
```

### Custom Missing Card Amount

To change the number of missing cards returned (default 5), you can use the `limit_missing` param.

```
GET https://triad.raelys.com/api/users/123217741707476995?limit_missing=1
```

### Private Data

You will receive the following response along with a 403 Forbidden status code if the user's collection is set to private.

```json
{
    "status": 403,
    "error": "User's card collection is set to private"
}
```
