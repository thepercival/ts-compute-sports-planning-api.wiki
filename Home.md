Welcome to the ts-compute-sports-planning-api wiki!

Here will be an link to the openapi file.
This project will implement ts openapi file with some typescript appliences.


## Request-flow

```mermaid
sequenceDiagram
        autonumber
        actor req as Planning<br/>requester 
        actor api as Planning<br/>API
        actor topic as Orchestrate<br/>Topic
        actor scheduled-orchestrator-process as Scheduled<br/>Orchestrator
        actor bptopic as BestPlanning<br/>Receiver Topic
        req->>api: GET {PlanningConfiguration}
        api->>req: 200/202/204 Planning|null
        api->>topic: 200/202/204 {PlanningConfiguration} 
        topic->>scheduled-orchestrator-process: 200/202/204 {PlanningConfiguration} 
        scheduled-orchestrator-process->>scheduled-orchestrator-process: orchestrate<br/>best-planning 
        scheduled-orchestrator-process->>bptopic: send-best<br/>planning 
        bptopic->>req: send-best<br/>planning 
```

## PlanningConfiguration

```json
{
  "categories": [
    {
      "categoryNr": 1,
      "poules": [6]
    },
    {
      "categoryNr": 2,
      "poules": [4, 4]
    }
  ],
  "sports": [
    {
      "sportNr": 1,
      "nrOfCycles": 1,
      "gameConfig": {
        "nrOfHomePlaces": 1,
        "nrOfAwayPlaces": 1,
        "nrOfReferees": 2
      },
      "fields": [
        {
          "fieldNr": 1,
          "pouleFilter": [
            {
              "categoryNr": 1,
              "pouleNrs": [1]
            }
          ]
        },
        {
          "fieldNr": 2,
          "pouleFilter": [
            {
              "categoryNr": 1,
              "pouleNrs": [2,3,4,5]
            }
          ]
        },
        {
          "fieldNr": 3,
          "pouleFilter": [
            {
              "categoryNr": 2,
              "pouleNrs": []
            }
          ]
        },
        {
            "fieldNr": 4,
            "pouleFilter": [
              {
                "categoryNr": null,
                "pouleNrs": []
              }
            ]
        }
      ],
      "selfReferee": null
    },
    {
      "sportNr": 1,
      "nrOfCycles": 1,
      "gameConfig": {
        "nrOfHomePlaces": 1,
        "nrOfAwayPlaces": 1,
        "nrOfReferees": 2
      },
      "fields": [
        {
          "fieldNr": 1,
          "pouleFilter": [
            {
              "categoryNr": null,
              "pouleNrs": []
            }
          ]
        },
        {
          "fieldNr": 2,
          "pouleFilter": [
            {
              "categoryNr": null,
              "pouleNrs": []
            }
          ]
        }
      ],
      "selfRefereeInfo": {
        "selfReferee": "OtherPoules",
        "nrOfReferees": 1
      }
    }
  ],
  "referees": [
    {
      "refereeNr": 1,
      "filter": [
        {
          "sportNr": 1,
          "categoryNr": 1
        }
      ]
    }
  ],
  "gameOrder": "CycleFirst|PouleFirst default CycleFirst",
  "maxNrOfGamesInARow" : {
        "withSelfReferee": false,
        "value": 3
  }
}
```

#### Explanation
1. Categories : Per category poules are defined: [6,5] means two poules with 11 places.
2. Sports : Each sport has field and each field can be assigned to one or more poules. A sport can be configured to use SelfReferee::SamePoule or SelfReferee::OtherPoules. Also the number of referees per competitor per batch should be defined.
3. Referees : Can be assigned to specific categories and sports

#### Constraints
1. There must be at least 1 category and 1 poule per category
2. There must be at least 1 sport and per sport each poule should play at least at 1 field
3. Referees or SelfReferees : When configured there should be enough referees to plan 1 game
4. GamesOrder.PerPoule will be ignored when multiple sports are configured