## Get NPC
```
GET https://triad.raelys.com/api/npcs/:id
```

#### Example

```
GET https://triad.raelys.com/api/npcs/2293762
```

```json
{
    "id": 2293762,
    "resident_id": 1005249,
    "name": "Memeroon",
    "patch": "2.51",
    "location": {
        "name": "Upper La Noscea",
        "region": "La Noscea",
        "x": 14,
        "y": 24
    },
    "quest": null,
    "rules": [
        "All Open"
    ],
    "rewards": [
      ...
    ]
}
```

### NPC List
```
GET https://triad.raelys.com/api/npcs
```

### NPC Search
```
GET https://triad.raelys.com/api/npcs?location_name_en_end=La%20Noscea
```

#### Example

```json
{
    "query": {
        "location_name_en_end": "La Noscea"
    },
    "count": 4,
    "results": [
      ...
    ]
}
```

---

### NPC Deck
Data is also available for an NPC's deck, but it is hidden by default. In order to retrieve this information, please include the query parameter `deck=1` with any of the calls above. For example:

```
GET https://triad.raelys.com/api/npcs/2293762?deck=1
```
