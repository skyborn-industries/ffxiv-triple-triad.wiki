## Get Card
```
GET https://triad.raelys.com/api/cards/:id
```

#### Example

```
GET https://triad.raelys.com/api/cards/240
```

```json
{
    "id": 240,
    "sort_id": 238,
    "name": "Omega",
    "description": "A self-evolving weapon originating from a distant star, Omega is able to upgrade its own functions and expand its armaments by analyzing data accumulated through combat with other powerful entities. It was research into this machine in its dormant state which allowed the ancient Allagans to achieve incredible advances in aetherochemical technologies.",
    "stars": 5,
    "patch": "4.4",
    "sell_price": 1500,
    "icon": "https://triad.raelys.com/images/cards/small/240.png",
    "image": "https://triad.raelys.com/images/cards/large/240.png",
    "stats": {
        "numeric": {
            "top": 6,
            "right": 9,
            "bottom": 3,
            "left": 10
        },
        "formatted": {
            "top": "6",
            "right": "9",
            "bottom": "3",
            "left": "A"
        }
    },
    "type": {
        "id": 0,
        "name": "Normal",
        "image": null
    },
    "owned": "44%",
    "sources": {
        "npcs": [],
        "pack": null,
        "drops": [
            "Raid: Alphascape V3.0",
            "Raid: Alphascape V4.0"
        ],
        "purchase": null
    }
}
```

## Card List
```
GET https://triad.raelys.com/api/cards
```

## Card Search
```
GET https://triad.raelys.com/api/cards?name_en_cont=y'shtola
```

#### Example

```json
{
    "query": {
        "name_en_cont": "y'shtola"
    },
    "count": 2,
    "results": [
      ...
    ]
}
```
