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
    User ->> run.py: Run script
    create participant Service
    run.py ->> Service: Initialize Service
    create participant Interface
    Service ->> Interface: Initialize Interface
    opt DOWNLOAD_DATA
        Strage ->> Interface: Download data
    end
    opt INIT_DB
        Interface ->> rdb: Initialize Relational DB
        Interface ->> tsdb: Initialize Time-Series DB
    end
    rdb ->> Interface: Import static_data
    opt PREPROCESS exists in cfg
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
    opt USE_DB
        Interface ->> rdb: Export static_data
    end
    run.py ->> Service: Call Service
    Service ->> Interface: Call Interface
    Interface ->> tsdb: Import dynamic_data
    loop Every subpackage
        Interface ->> Subpackage: Call Subpackage with dynamic_data
        Subpackage ->> Interface: Return result
        Interface ->> Interface: Update dynamic_data from result
    end
    opt USE_DB
        Interface ->> tsdb: Export dynamic_data
    end
```
