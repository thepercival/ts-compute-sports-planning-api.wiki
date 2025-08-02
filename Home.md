Welcome to the ts-compute-sports-planning-api wiki!

Here will be an link to the openapi file.
This project will implement ts openapi file with some typescript appliences.


## Request-flow
(move to ts-sports-scheduler-api)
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

Compute -> 

planningOrchestration: Genereer batchPlannings, test per batchPlanning alle gamesInARow, per gamesInARow kun je dan nog de verschillende refereeOptions hebben!
Zijn dit veschillende oplossingen?? Hoe en wanneer presenteer je wat naar de gebruiker?


Wanneer er een PlanningRegquest binnenkomt, moet je de volgende zaken weten om een strategy te bepalen:
  Gebruiker laten kiezen wat hij belangrijk vindt, 

OrchestratorPart {
  Eerst moet de beste oplossing worden gevonden voor ( nrOfGamesInARow == >2 ). Daarna kunnen gamesInARow onderzocht worden!
  Daarna kun je de gebruiker de mogelijkheid geven {
    a. zo min mogelijk wedstrijdronden ( nrOfGamesInARow == >2 )
    b. [>-2,-2,-1, 1, 2, >2] minimaal nrOfGamesInARow spelen achter elkaar spelen/rust per deelnemer, maar meer wedstrijdronden    
    Je moet de gebruiker laten zien, hoeveel wedstrijdronden / tov rust/spelen het systeem heeft aan te beiden.
    En ook welke nog geoptimaliseerd kunnen worden.     
  }
}

## PlanningRequest

[planningRequest.d.ts](https://github.com/thepercival/ts-sports-planning/raw/refs/heads/main/src/planningRequest.ts)

#### Explanation
1. Categories : Per category poules are defined: [6,5] means two poules with 11 places.
2. Sports : Each sport has field and each field can be assigned to one or more poules. A sport can be configured to use SelfReferee::SamePoule or SelfReferee::OtherPoules. Also the number of referees per competitor per batch should be defined.
3. Referees : Can be assigned to specific categories and sports

#### Constraints
1. There must be at least 1 category and 1 poule per category
2. There must be at least 1 sport and per sport each poule should play at least at 1 field
3. Referees or SelfReferees : When configured there should be enough referees to plan 1 game
4. GamesOrder.PerPoule will be ignored when multiple sports are configured
5. When Field.Poulefilters are used, all pouleNrs, should be available