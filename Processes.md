# i-SAS Program
## Service Sequence
```mermaid
sequenceDiagram
    actor User
    participant datadrive
    create participant Interface
    User ->> Interface: Initialize Interface with static_data
    datadrive ->> Interface: Import static_data
    opt PREPEOCESS exists in cfg
        create participant preprocess
        Interface ->> preprocess: Run preprocess
        destroy preprocess
        preprocess ->> Interface: Return static_data
    end
    loop Every subpackage
        create participant Subpackage
        Interface ->> Subpackage: Initialize Subpackage
        Interface ->> Subpackage: Set model with static_data
        Subpackage ->> Interface: Update static_data
    end
    User ->> Interface: Call Intarface with dynamic_data
    datadrive ->> Interface: Import dynamic_data
    loop Every subpackage
        Interface ->> Subpackage: Call Subpackage with dynamic_data
        Subpackage ->> Interface: Return result
        Interface ->> Interface: Update dynamic_data from result
    end
    Interface ->> User: Return dynamic_data
```

## Project Sequence
```mermaid
sequenceDiagram
    actor User
    box rgb(80,80,80) DB
        participant rdb as Relational DB
        participant tsdb as Time-Series DB / ShareDrive
    end
    participant datadrive
    create participant run.py
    User ->> run.py: run
    create participant Service
    run.py ->> Service: init
    create participant Interface
    Service ->> Interface: init
    Interface ->> rdb: pull_data
    rdb -->> Interface: static_data
    Interface ->> datadrive: import
    datadrive -->> Interface: static_data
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
    Interface ->> rdb: push_data
    Interface -->> rdb: static_data
    run.py ->> Service: call
    Service ->> Interface: call
    Interface ->> tsdb: pull_data
    tsdb -->> Interface: dynamic_data
    loop Every subpackage
        Interface ->> Subpackage: call
        Subpackage -->> Interface: dynamic_data
    end
    Interface ->> tsdb: push_data
    Interface -->> tsdb: dynamic_data
```
