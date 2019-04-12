## Get Deck
```
GET https://triad.raelys.com/api/decks/:id
```

#### Example

```
GET https://triad.raelys.com/api/decks/3
```

```json
{
    "user": "Raelys",
    "purpose": {
        "type": "Rule",
        "name": "Reverse"
    },
    "rating": 1,
    "cards": [
      ...
    ]
}
```

## Deck List
```
GET https://triad.raelys.com/api/decks
```

## Deck Search
```
GET https://triad.raelys.com/api/decks?rule_name_en_eq=Ascension
```

#### Example

```json
{
    "query": {
        "rule_name_en_eq": "Ascension"
    },
    "count": 1,
    "results": [
      ...
    ]
}
```
