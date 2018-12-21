## Get NPC
```
GET https://triad.raelys.com/npcs/:id
```

#### Example

```
GET https://triad.raelys.com/npcs/2293762
```

```json
{
    "id": 2293762,
    "resident_id": 1005249,
    "name": "Memeroon",
    "patch": "2.51",
    "location": {
        "name": "Upper La Noscea",
        "x": 14,
        "y": 24
    },
    "quest": null,
    "rules": [
        "All Open"
    ],
    "rewards": [
        {
            "id": 37,
            "sort_id": 56,
            "name": "Memeroon",
            "description": "“Stop, stop, stop! Memeroon give you shinies! Many, many shinies to repay repayments!”",
            "stars": 2,
            "patch": "2.51",
            "sell_price": 300,
            "icon": "https://triad.raelys.com/images/cards/small/37.png",
            "image": "https://triad.raelys.com/images/cards/large/37.png",
            "stats": {
                "numeric": {
                    "top": 6,
                    "right": 6,
                    "bottom": 6,
                    "left": 2
                },
                "formatted": {
                    "top": "6",
                    "right": "6",
                    "bottom": "6",
                    "left": "2"
                }
            },
            "type": {
                "id": 3,
                "name": "Beastman",
                "image": "https://triad.raelys.com/images/cards/types/3.png"
            }
        },
        {
            "id": 14,
            "sort_id": 23,
            "name": "Amalj'aa",
            "description": "The Amalj'aa are a race of nomadic beastmen who inhabit the grasslands of Paglth'an, where they subsist by hunting the native wildlife. They share a long and bitter history of conflict with the people of Ul'dah. Trained in the arts of war from a tender age, all members of an Amalj'aa clan, old and young, male and female, are skilled warriors. They also boast a fine mastery of metallurgy, and their weapons fetch a tidy sum from those seeking arms of quality.",
            "stars": 1,
            "patch": "2.51",
            "sell_price": 100,
            "icon": "https://triad.raelys.com/images/cards/small/14.png",
            "image": "https://triad.raelys.com/images/cards/large/14.png",
            "stats": {
                "numeric": {
                    "top": 1,
                    "right": 4,
                    "bottom": 7,
                    "left": 1
                },
                "formatted": {
                    "top": "1",
                    "right": "4",
                    "bottom": "7",
                    "left": "1"
                }
            },
            "type": {
                "id": 3,
                "name": "Beastman",
                "image": "https://triad.raelys.com/images/cards/types/3.png"
            }
        },
        {
            "id": 2,
            "sort_id": 2,
            "name": "Tonberry",
            "description": "Little is known about this inscrutable race of manlike creatures that inhabits the ruins of Nym─a culture that reached its peak during the Fifth Astral Era. Tonberries wear clothing and are adept in the use of complex tools, both of which would seem to suggest a civilized level of intelligence. Recently discovered texts from Nymian times suggest that the green denizens of the Wanderer's Palace are the carriers of a terrible pestilence.",
            "stars": 1,
            "patch": "2.51",
            "sell_price": 100,
            "icon": "https://triad.raelys.com/images/cards/small/2.png",
            "image": "https://triad.raelys.com/images/cards/large/2.png",
            "stats": {
                "numeric": {
                    "top": 2,
                    "right": 2,
                    "bottom": 7,
                    "left": 2
                },
                "formatted": {
                    "top": "2",
                    "right": "2",
                    "bottom": "7",
                    "left": "2"
                }
            },
            "type": {
                "id": 0,
                "name": "Normal",
                "image": null
            }
        }
    ]
}
```

### NPC List
```
GET https://triad.raelys.com/npcs
```

### NPC Search
```
GET https://triad.raelys.com/npcs?location_end=La%20Noscea
```

#### Example

```json
{
    "query": {
        "location_end": "La Noscea"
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
GET https://triad.raelys.com/npcs/2293762?deck=1
```
