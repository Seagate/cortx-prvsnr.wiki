# Dependency Graph: Cortx Software
<!-- Ref: https://plantuml.com/mindmap-diagram -->

![Dependency Graph](uploads/dependency-graph/dependency_graph.png)

```puml
@startuml
digraph dependency {
size="25,25";
    {rank=same; OS;}
    {rank=same; "3rd Party" "IO Stack" "Control Stack";}

    "3rd Party" -> OS;
    "3rd Party" -> Lustre;
    Motr -> Lustre;
    Motr -> "IO Stack";
    S3Server -> Motr;
    Hare -> Motr;
    
}
@enduml
```
