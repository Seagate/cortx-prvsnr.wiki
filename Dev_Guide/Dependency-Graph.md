# Dependency Graph: Cortx Software
<!-- Ref: https://www.graphviz.org/doc/info/lang.html -->

A diagramatic representation of package dependency graph  

![Dependency Graph](uploads/dependency-graph/dependency_graph.png)
<!-- 
```puml
@startdot
digraph PackageDependencyGraph {
    size="25,25";
    node [style=rounded shape=box];
    {
        rank=same;
        OS [color=red];
    }
    {
        rank=same;
        "3rd Party" [color=blue];
        "IO Stack" [color=green];
        "Control Stack" [color=green];
        HA [color=blue];
    }

    "3rd Party" -> OS;
    Lustre -> "3rd Party";
    OpenLDAP -> {"3rd Party" S3Server};
    ElasticSearch -> {"3rd Party" CSM};
    Kibana -> {"3rd Party" CSM};
    Statsd -> ElasticSearch;
    CorosyncPacemaker -> "3rd Party";
    Haproxy -> {"3rd Party" S3Server};
    RabbitMQ -> {"3rd Party" S3Server CSM SSPL};
    
    Motr -> Lustre;
    Motr -> "IO Stack";
    S3Server -> Motr;
    Hare -> Motr;
    
    SSPL -> "Control Stack";
    CSM -> "Control Stack";
    UDS -> "Control Stack";
    UDS -> CSM;
    
    ElasticSearch -> CSM;
    Kibana -> CSM;
    CorosyncPacemaker -> HA;
    
    overlap=false
    label="Package dependency model for Cortx"
    fontsize=24;
}
@enddot
```
