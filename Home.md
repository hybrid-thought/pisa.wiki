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
[JSON Schema](Interchange.md)

## Instructions
### Instantiation Operations
  - [InstantiateStep](InstantiateStep.md)
  - [InstantiateProcess](InstantiateProcess.md)

### Communication Operations
  - [SendEvent](SendEvent.md)

### Parameter Operations
  - [EmptyParameter](EmptyParameter.md)
  - [SplitParameter](SplitParameter.md)
  - [CopyParameterFrom](CopyParameterFrom.md)
  - [CopyParameterTo](CopyParameterTo.md)
  - [GetParameter](GetParameter.md)
  - [PutParameter](PutParameter.md)
  - [PostParameter](PostParameter.md)
  - [PatchParameter](PatchParameter.md)
  - [DeleteParameter](DeleteParameter.md)

### Transaction Operations
  - [BeginTransaction](BeginTransaction.md)
  - [CommitTransaction](CommitTransaction.md)
  - [RollbackTransaction](RollbackTransaction.md)

### Timer Operations
  - [StartTimer](StartTimer.md)
  - [StopTimer](StopTimer.md)

## Components
  - [Templates](Templates.md)
  - [Objects](Objects.md)
  - [Tasks](Tasks.md)
  -
