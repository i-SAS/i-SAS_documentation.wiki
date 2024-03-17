# i-SAS Program
## Service Sequence
```mermaid
sequenceDiagram
    actor User
    box rgb(80,80,80) DB
    participant rdb as Relational DB
    participant tsdb as Time-Series DB / ShareDrive
    end
    create participant Interface
    User ->> Interface: init
    alt User provides static_data
        User -->> Interface: static_data
    else Use DB
        Interface ->> rdb: pull_data
        rdb -->> Interface: static_data
    end
    opt Preprocess exists in cfg
        create participant preprocess
        Interface ->> preprocess: run
        destroy preprocess
        preprocess -->> Interface: static_data
    end
    loop Every subpackage
        create participant Subpackage
        Interface ->> Subpackage: init
        Interface ->> Subpackage: set_model
        Interface -->> Subpackage: static_data
        Interface ->> Interface: update_static_data
    end
    opt Use DB
        Interface ->> rdb: push_data
        Interface -->> rdb: static_data
    end
    User ->> Interface: call
    alt User provides dynamic_data
        User -->> Interface: dynamic_data
    else Use DB
        Interface ->> tsdb: pull_data
        tsdb -->> Interface: dynamic_data
    end
    loop Every subpackage
        Interface ->> Subpackage: call
        Subpackage -->> Interface: dynamic_data
    end
    opt Use DB
        Interface ->> tsdb: push_data
        Interface -->> tsdb: dynamic_data
    end
    Interface -->> User: dynamic_data
```

## Projcet Sequence (WIP)
```mermaid
```
