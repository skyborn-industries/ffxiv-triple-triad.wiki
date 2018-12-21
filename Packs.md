## Get Pack
```
GET https://triad.raelys.com/packs/:id
```

#### Example

```
GET https://triad.raelys.com/packs/1
```

```json
{
    "id": 1,
    "name": "Bronze Triad Card",
    "cost": 520,
    "cards": [
      ...
    ]
}
```

### Pack List
```
GET https://triad.raelys.com/packs
```

### Pack Search
```
GET https://triad.raelys.com/packs?name_start=imperial
```

#### Example

```json
{
    "query": {
        "name_start": "imperial"
    },
    "count": 1,
    "results": [
        {
            "id": 6,
            "name": "Imperial Triad Card",
            "cost": 2160,
            "cards": [
              ...
            ]
        }
    ]
}
```
