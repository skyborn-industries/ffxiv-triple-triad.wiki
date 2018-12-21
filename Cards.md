## Get Card
```
GET https://triad.raelys.com/cards/:id
```

#### Example

```
GET https://triad.raelys.com/cards/240
```

```json
[
  {
      "id": 240,
      "sort_id": 227,
      "name": "Omega",
      "description": "A self-evolving weapon originating from a distant star, Omega is able to upgrade its own functions and expand its armaments by analyzing data accumulated through combat with other powerful entities. It was research into this machine in its dormant state which allowed the ancient Allagans to achieve incredible advances in aetherochemical technologies.",
      "stars": 5,
      "patch": "4.4",
      "sell_price": 1500,
      "icon": "https://triad.raelys.com/images/cards/small/240.png",
      "image": "https://triad.raelys.com/images/cards/large/240.png",
      "sources": {
          "npcs": [],
          "pack": null,
          "drops": [
              "Alphascape V3.0",
              "Alphascape V4.0"
          ],
          "purchase": 0
      },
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
      }
  }
]
```

## Card List
```
GET https://triad.raelys.com/cards
```

## Card Search
```
GET https://triad.raelys.com/cards?name_cont=y'shtola
```

#### Example

```json
{
    "query": {
        "name_cont": "y'shtola"
    },
    "count": 2,
    "results": [
        {
            "id": 49,
            "sort_id": 142,
            "name": "Y'shtola",
            "description": "“The seas continue to rise while the lesser moon continues to fall, and ilm by ilm, the world becomes ever more unlike itself.”",
            "stars": 3,
            "patch": "2.51",
            "sell_price": 500,
            "icon": "https://triad.raelys.com/images/cards/small/49.png",
            "image": "https://triad.raelys.com/images/cards/large/49.png",
            "sources": {
                "npcs": [
                    {
                        "id": 2293792,
                        "resident_id": 1006273,
                        "name": "Gegeruju",
                        "patch": "2.51",
                        "location": {
                            "name": "Eastern La Noscea",
                            "x": 33,
                            "y": 30
                        },
                        "quest": {
                            "id": 66053,
                            "name": "All Good Things",
                            "link": "https://www.garlandtools.org/db/#quest/66053"
                        },
                        "rules": [
                            "Swap",
                            "Sudden Death"
                        ]
                    },
                    {
                        "id": 2293793,
                        "resident_id": 1003281,
                        "name": "R'ashaht Rhiki",
                        "patch": "2.51",
                        "location": {
                            "name": "Limsa Lominsa Upper Decks",
                            "x": 13,
                            "y": 12
                        },
                        "quest": {
                            "id": 66219,
                            "name": "Wood's Will Be Done",
                            "link": "https://www.garlandtools.org/db/#quest/66219"
                        },
                        "rules": [
                            "Same",
                            "Plus"
                        ]
                    }
                ],
                "pack": null,
                "drops": [],
                "purchase": 0
            },
            "stats": {
                "numeric": {
                    "top": 7,
                    "right": 8,
                    "bottom": 1,
                    "left": 4
                },
                "formatted": {
                    "top": "7",
                    "right": "8",
                    "bottom": "1",
                    "left": "4"
                }
            },
            "type": {
                "id": 2,
                "name": "Scion",
                "image": "https://triad.raelys.com/images/cards/types/2.png"
            }
        },
        {
            "id": 166,
            "sort_id": 193,
            "name": "Heavensward Y'shtola",
            "description": "“If the Ascians will go to any lengths to resurrect their god, then we must needs be as committed to our cause─to unmask them and their schemes, and to crush them both utterly.”",
            "stars": 4,
            "patch": "3.4",
            "sell_price": 800,
            "icon": "https://triad.raelys.com/images/cards/small/166.png",
            "image": "https://triad.raelys.com/images/cards/large/166.png",
            "sources": {
                "npcs": [],
                "pack": null,
                "drops": [
                    "Achievement: Triple-Decker VI"
                ],
                "purchase": 0
            },
            "stats": {
                "numeric": {
                    "top": 9,
                    "right": 9,
                    "bottom": 2,
                    "left": 5
                },
                "formatted": {
                    "top": "9",
                    "right": "9",
                    "bottom": "2",
                    "left": "5"
                }
            },
            "type": {
                "id": 2,
                "name": "Scion",
                "image": "https://triad.raelys.com/images/cards/types/2.png"
            }
        }
    ]
}
```
