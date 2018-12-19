Power TECHNIQUE

`{
    "effectTrigger": {
      "primary": "useFromLocation",
      "useFromLocationTriggerEffect": "$power: Technique",
      "useFromLocationTriggerLocation": "board"
    },
    "action": {
      "primary": "verify target",
      "comparisonOperators": "==",
      "value": "1"
    },
    "target": {
      "primary": "card",
      "cardProperty": "eligibleToAttack",
      "criteria": {
        "passing": "this card"
      }
    },
    "effectName": "power"
  },
  {
    "action": {
      "primary": "use power"
    },
    "target": {},
    "effectComplete": {
      "primary": "trigger next effect"
    }
  },
  {
    "action": {
      "primary": "modify stats",
      "operation": "-",
      "magnitude": "1"
    },
    "target": {
      "primary": "card",
      "cardProperty": "attacksLeft",
      "criteria": {
        "passing": "this card"
      }
    },
    "effectComplete": {
      "primary": "trigger next effect"
    }
  },
  {
    "action": {
      "primary": "add card to hand"
    },
    "target": {
      "primary": "card",
      "count": "1",
      "criteria": {
        "name": "Mellow Poison"
      }
    },
    "effectComplete": {
      "primary": "trigger next effect"
    },
    "effectName": "card"
  },
  {
    "action": {
      "primary": "play card"
    },
    "target": {
      "primary": "card",
      "criteria": {
        "passing": "$card"
      }
    },
    "effectName": ""
  }`

Power TECHNIQUES

`{
    "effectTrigger": {
      "primary": "useFromLocation",
      "useFromLocationTriggerEffect": "$power: Techniques",
      "useFromLocationTriggerLocation": "board"
    },
    "action": {
      "primary": "verify target",
      "comparisonOperators": "==",
      "value": "1"
    },
    "target": {
      "primary": "card",
      "cardProperty": "eligibleToAttack",
      "criteria": {
        "passing": "this card"
      }
    },
    "effectName": "power"
  },
  {
    "action": {
      "primary": "use power"
    },
    "target": {},
    "effectComplete": {
      "primary": "trigger next effect"
    }
  },
  {
    "action": {
      "primary": "modify stats",
      "operation": "-",
      "magnitude": "1"
    },
    "target": {
      "primary": "card",
      "cardProperty": "attacksLeft",
      "criteria": {
        "passing": "this card"
      }
    },
    "effectComplete": {
      "primary": "trigger next effect"
    }
  },
  {
    "action": {
      "primary": "conjure"
    },
    "target": {
      "primary": "card",
      "criteria": {
        "class": "Gemini"
      }
    }
  }`

Cible, inflige des dégâts + effet

`[
  {
    "action": {
      "primary": "target custom"
    },
    "target": {
      "primary": "card",
      "criteria": {
        "from": "board",
        "player": "opponent"
      }
    },
    "effectComplete": {
      "primary": "trigger next effect"
    }
  },
  {
    "action": {
      "primary": "deal damage",
      "magnitude": "20"
    },
    "target": {
      "primary": "card",
      "criteria": {
        "passing": "$target"
      }
    },
    "effectComplete": {
      "primary": "trigger next effect"
    }
  },
  {
    "action": {
      "primary": "modify stats",
      "operation": "=",
      "magnitude": "1"
    },
    "target": {
      "primary": "card",
      "cardProperty": "knocked-back",
      "criteria": {
        "passing": "$target"
      }
    }
  }
]`

Hide when attacked

`  {
    "action": {
      "primary": "modify stats",
      "operation": "=",
      "magnitude": "1",
      "undo": {
        "primary": "event",
        "event": "leavesBoard"
      }
    },
    "target": {
      "primary": "card",
      "cardProperty": "hidden",
      "criteria": {
        "passing": "this card",
        "from": "board"
      },
      "exclude": {
        "stat": "stat-crippled=1"
      }
    },
    "depth": null,
    "effectName": "defensive"
  }`

Defensive, if 3 cosmo left, burn it, skip the attack and then cosmo +1

`  {
    "action": {
      "primary": "verify target",
      "comparisonOperators": ">=",
      "value": "3"
    },
    "target": {
      "primary": "owner",
      "playerProperty": "mana"
    },
    "depth": null,
    "effectName": "defensive"
  },
  {
    "action": {
      "primary": "modify stats",
      "operation": "-",
      "magnitude": "3"
    },
    "target": {
      "primary": "owner",
      "playerProperty": "mana"
    },
    "effectComplete": {
      "primary": "trigger next effect"
    },
    "depth": null
  },
  {
    "action": {
      "primary": "modify stats",
      "operation": "=",
      "magnitude": "1",
      "undo": {
        "primary": "event",
        "event": "combatEnd"
      }
    },
    "target": {
      "primary": "card",
      "cardProperty": "hidden",
      "criteria": {
        "passing": "this card",
        "from": "board"
      }
    },
    "effectComplete": {
      "primary": "trigger next effect"
    },
    "depth": null
  },
  {
    "action": {
      "primary": "future turn",
      "turnCount": "1",
      "undo": {
        "primary": "permanent"
      }
    },
    "target": {},
    "depth": null,
    "effectName": ""
  },
  {
    "action": {
      "primary": "modify stats",
      "operation": "+",
      "magnitude": "1"
    },
    "target": {
      "primary": "owner",
      "playerProperty": "mana"
    },
    "effectComplete": {
      "primary": "trigger next effect"
    },
    "depth": null
  }`

Power : destroy a card with max 3 def

`  {
    "action": {
      "primary": "use power"
    },
    "target": {},
    "effectComplete": {
      "primary": "trigger next effect"
    },
    "depth": null,
    "effectName": "power"
  },
  {
    "action": {
      "primary": "destroy card"
    },
    "target": {
      "primary": "card",
      "selector": {
        "primary": "owner",
        "modalSelect": "Cards with >= 3 health."
      },
      "count": "1",
      "criteria": {
        "from": "board",
        "player": "opponent",
        "type": "Unit",
        "stat": "stat-health<=3"
      }
    },
    "effectComplete": {
      "primary": "trigger next effect"
    },
    "depth": null
  },
  {
    "action": {
      "primary": "modify stats",
      "operation": "+",
      "magnitude": "1",
      "undo": {
        "primary": "target event",
        "event": "leavesBoard"
      }
    },
    "target": {
      "primary": "card",
      "cardProperty": "eaten",
      "criteria": {
        "from": [
          "afterlife",
          "board",
          "deck",
          "hand",
          "playPreview",
          "stasis",
          "twist",
          "weapon"
        ],
        "player": "owner",
        "name": "Golden Bakasura",
        "type": "Unit"
      }
    },
    "effectComplete": {
      "primary": "trigger next effect"
    },
    "depth": null
  },
  {
    "action": {
      "primary": "heal",
      "magnitude": "3"
    },
    "target": {
      "primary": "card",
      "criteria": {
        "passing": "this card"
      }
    },
    "depth": null,
    "effectName": ""
  }`

Passive : defense sur cartes adjacentes

`  {
    "action": {
      "primary": "trigger on event",
      "event": {
        "primary": "invoked"
      },
      "undo": {
        "primary": "event",
        "event": "leavesBoard"
      }
    },
    "target": {
      "primary": "owner"
    },
    "effectComplete": {
      "primary": "trigger next effect"
    },
    "depth": null,
    "effectName": "invoke"
  },
  {
    "action": {},
    "target": {},
    "effectComplete": {
      "primary": "trigger next effect"
    },
    "depth": null,
    "effectName": "repeatEnd"
  },
  {
    "action": {},
    "target": {},
    "effectComplete": {
      "primary": "trigger next effect"
    },
    "depth": null,
    "effectName": "repeat"
  },
  {
    "action": {
      "primary": "trigger event",
      "event": {
        "primary": "reset"
      }
    },
    "target": {
      "primary": "card",
      "criteria": {
        "passing": "this card"
      }
    },
    "effectComplete": {
      "primary": "trigger next effect"
    },
    "depth": null,
    "effectName": ""
  },
  {
    "action": {
      "primary": "assign variable"
    },
    "target": {
      "primary": "card",
      "cardProperty": "posX",
      "criteria": {
        "passing": "this card"
      }
    },
    "effectComplete": {
      "primary": "trigger next effect"
    },
    "effectName": "thisPosX"
  },
  {
    "action": {
      "primary": "modify stats",
      "operation": "=",
      "magnitude": "1",
      "undo": {
        "primary": "event",
        "event": "reset"
      }
    },
    "target": {
      "primary": "card",
      "cardProperty": "shadow zone",
      "count": "1",
      "criteria": {
        "from": "board",
        "player": "owner",
        "stackPosition": "$thisPosX+1"
      }
    },
    "effectComplete": {
      "primary": "trigger next effect"
    },
    "depth": null,
    "effectName": "toRight"
  },
  {
    "action": {
      "primary": "modify stats",
      "operation": "=",
      "magnitude": "1",
      "undo": {
        "primary": "event",
        "event": "reset"
      }
    },
    "target": {
      "primary": "card",
      "cardProperty": "shadow zone",
      "count": "1",
      "criteria": {
        "from": "board",
        "player": "owner",
        "stackPosition": "$thisPosX-1"
      }
    },
    "depth": null,
    "effectName": "toLeft"
  }`

Invoke : if the card stays 5 turns, destroy 2 opponent cards

`  {
    "action": {
      "primary": "future turn",
      "turnCount": "5",
      "undo": {
        "primary": "event",
        "event": "leavesBoard"
      }
    },
    "target": {},
    "depth": null,
    "effectName": "invoke"
  },
  {
    "action": {
      "primary": "destroy card"
    },
    "target": {
      "primary": "card",
      "selector": {
        "primary": "owner"
      },
      "count": "2",
      "criteria": {
        "from": "board",
        "player": "opponent",
        "type": "Unit"
      }
    },
    "depth": null,
    "effectName": ""
  }`

Passive : when attacked 25% chance to root

`  {
    "action": {
      "primary": "chance",
      "odds": ".25"
    },
    "target": {},
    "depth": null,
    "effectName": "defensive"
  },
  {
    "action": {
      "primary": "root"
    },
    "target": {
      "primary": "card",
      "criteria": {
        "passing": "$attacker",
        "from": "board",
        "type": "Unit"
      }
    },
    "depth": null,
    "effectName": ""
  }`

Passive : ATK+1 for each type of opponent card on board

`  {
    "action": {},
    "target": {},
    "effectComplete": {
      "primary": "trigger next effect"
    },
    "depth": null,
    "effectName": "offensive"
  },
  {
    "action": {},
    "target": {},
    "effectComplete": {
      "primary": "trigger next effect"
    },
    "depth": null,
    "effectName": "defensive"
  },
  {
    "action": {
      "primary": "assign variable"
    },
    "target": {
      "primary": "card",
      "cardProperty": "count",
      "criteria": {
        "from": "board",
        "player": "opponent",
        "type": "Unit"
      }
    },
    "effectComplete": {
      "primary": "trigger next effect"
    },
    "depth": null,
    "effectName": "enemyBoard"
  },
  {
    "action": {
      "primary": "modify stats",
      "operation": "+",
      "magnitude": "$enemyBoard",
      "undo": {
        "primary": "event",
        "event": "combatEnd"
      }
    },
    "target": {
      "primary": "card",
      "cardProperty": "atk",
      "criteria": {
        "passing": "this card",
        "from": "board"
      }
    },
    "depth": null
  }`

Steal cosmo from opponent

`  {
    "action": {
      "primary": "give mana",
      "magnitude": "2"
    },
    "target": {
      "primary": "owner",
      "playerProperty": "mana"
    },
    "effectComplete": {
      "primary": "trigger next effect"
    },
    "effectName": "invoke"
  },
  {
    "action": {
      "primary": "modify stats",
      "operation": "-",
      "magnitude": "2"
    },
    "target": {
      "primary": "opponent",
      "playerProperty": "mana"
    },
    "effectName": ""
  }`

Random damages

`[
  {
    "effectTrigger": {
      "primary": "invoke"
    },
    "action": {
      "primary": "assign variable"
    },
    "target": {
      "primary": "value",
      "value": "1,3",
      "random": "random number"
    },
    "effectComplete": {
      "primary": "trigger next effect"
    },
    "effectName": "Random"
  },
  {
    "action": {
      "primary": "deal damage",
      "magnitude": "20"
    },
    "target": {
      "primary": "card",
      "count": "$Random",
      "criteria": {
        "from": "board",
        "player": "opponent",
        "type": "unit"
      }
    }
  }
]`

Modify stats if card on the board

`  {
    "action": {
      "primary": "verify target"
    },
    "target": {
      "primary": "card",
      "criteria": {
        "from": "board",
        "player": "owner",
        "name": "Subaki"
      }
    },
    "effectName": "invoke"
  },
  {
    "action": {
      "primary": "modify stats",
      "operation": "+",
      "magnitude": "2",
      "undo": {
        "primary": "event",
        "event": "leavesBoard"
      }
    },
    "target": {
      "primary": "card",
      "cardProperty": "health",
      "criteria": {
        "passing": "this card"
      }
    },
    "effectName": ""
  }`

Send an opponent knight from board to hand

`  {
    "action": {
      "primary": "send to hand"
    },
    "target": {
      "primary": "card",
      "selector": {
        "primary": "system"
      },
      "count": "1",
      "criteria": {
        "from": "hand",
        "player": "opponent"
      }
    },
    "effectComplete": {
      "primary": "trigger next effect"
    },
    "effectName": "invoke"
  }`

Destroy a knight on board, in hand and in deck

`  {
    "action": {
      "primary": "destroy card"
    },
    "target": {
      "primary": "card",
      "count": "1",
      "criteria": {
        "from": "board",
        "player": "opponent",
        "type": "unit"
      }
    },
    "effectComplete": {
      "primary": "trigger next effect"
    },
    "effectName": "invoke"
  },
  {
    "action": {
      "primary": "destroy card"
    },
    "target": {
      "primary": "card",
      "count": "1",
      "criteria": {
        "from": "deck",
        "player": "opponent",
        "type": "unit"
      }
    },
    "effectComplete": {
      "primary": "trigger next effect"
    }
  },
  {
    "action": {
      "primary": "destroy card"
    },
    "target": {
      "primary": "card",
      "count": "1",
      "criteria": {
        "from": "hand",
        "player": "opponent",
        "type": "unit"
      }
    }
  }`

Send all opponent cards in hand and lower cost

`  {
    "action": {
      "primary": "send to hand",
      "player": "opponent"
    },
    "target": {
      "primary": "card",
      "criteria": {
        "from": "board",
        "player": "opponent",
        "type": "unit"
      }
    },
    "effectComplete": {
      "primary": "trigger next effect"
    },
    "effectName": "invoke"
  },
  {
    "action": {
      "primary": "modify stats",
      "operation": "-",
      "magnitude": "2",
      "undo": {
        "primary": "target event",
        "event": "leavesBoard"
      }
    },
    "target": {
      "primary": "card",
      "cardProperty": "cost",
      "criteria": {
        "from": "hand",
        "player": "opponent"
      }
    },
    "effectName": ""
  }`