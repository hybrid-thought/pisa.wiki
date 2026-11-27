# Process Instruction Set and Architecture

```mermaid
flowchart
subgraph tasks["Task Service"]
  activity["Activity"]
  process["Process"]

  activity -.-> process
  activity -.-> activity
end

interpreter["Interpreter"]
timer["Timer Service"]

subgraph objects["Object Service"]
  transaction["Transaction Service"]
  template["Template Service"]
  data@{shape: procs, label: "Data Service"}

  transaction -.-> data
end

timer <-.-> interpreter
transaction <-.-> interpreter
interpreter -.-> activity
interpreter -.-> template
template -.-> activity
```

## Interchange
[JSON Schema](Interchange)

## Instructions
### Instantiation Operations
  - [InstantiateStep](InstantiateStep)
  - [InstantiateProcess](InstantiateProcess)

### Communication Operations
  - [SendEvent](SendEvent)

### Parameter Operations
  - [EmptyParameter](EmptyParameter)
  - [SplitParameter](SplitParameter)
  - [CopyParameterFrom](CopyParameterFrom)
  - [CopyParameterTo](CopyParameterTo)
\
### Transaction Operations
  - [BeginTransaction](BeginTransaction)
  - [CommitTransaction](CommitTransaction)
  - [RollbackTransaction](RollbackTransaction)

### Object Operations
  - [FindObject](FindObject)
  - [CreateObject](CreateObject)
  - [ReadObject](ReadObject)
  - [UpdateObject](UpdateObject)
  - [DeleteObject](DeleteObject)

### Timer Operations
  - [StartTimer](StartTimer)
  - [StopTimer](StopTimer)

## Components
  - [Object Service](Objects)
      - [Templates](Templates)
  - [Task Service](Tasks)
  - [Timer Service](Timers)
