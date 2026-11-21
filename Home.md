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
  rest@{shape: procs, label: "RESTful Service"}

  transaction -.-> rest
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
  - [GetParameter](GetParameter)
  - [PutParameter](PutParameter)
  - [PostParameter](PostParameter)
  - [PatchParameter](PatchParameter)
  - [DeleteParameter](DeleteParameter)

### Transaction Operations
  - [BeginTransaction](BeginTransaction)
  - [CommitTransaction](CommitTransaction)
  - [RollbackTransaction](RollbackTransaction)

### Timer Operations
  - [StartTimer](StartTimer)
  - [StopTimer](StopTimer)

## Components
  - [Templates](Templates)
  - [Objects](Objects)
  - [Tasks](Tasks)
  -
