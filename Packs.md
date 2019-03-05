## Get Pack
```
GET https://triad.raelys.com/api/packs/:id
```

#### Example

```
GET https://triad.raelys.com/api/packs/1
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
GET https://triad.raelys.com/api/packs
```

### Pack Search
```
GET https://triad.raelys.com/api/packs?name_en_start=imperial
```

#### Example

```json
{
    "query": {
        "name_en_start": "imperial"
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
