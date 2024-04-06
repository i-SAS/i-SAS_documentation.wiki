# Overview

i-SAS manages various data in the system, that is imported and exported in the i-SAS program.
Note that some data must be created by the developer before the program can be executed.

## Range of i-SAS Data
### Definition

"i-SAS Data" is defined as entities of the information that is retained on the i-SAS system, and imported and exported by i-SAS programs in executing a project.

Examples of "i-SAS Data"
- Measured value by the sensor
- Structural models such as finite element models
- Time series data of calculated results
- Package configuration file

Example of NOT "i-SAS Data"
- Source code
- Python package management file
- Documentation file
- Outputs of function which are not exported to database or file

## Operation

### Data Systems
We assume using properly three data systems for the actual DT project.

#### 1. Realtime Data System
Realtime Data System is used in real-time streaming between containers.
It specializes in immediate one-way data communication, and the data is deleted every iteration.

#### 2. Onboard Data System (Optional)
If the on-boarding environment is under an unstable network, On-board Data System retains sensing and calculated data in short to medium term.

#### 3. Offboard Data System
Off-board Data System retains sensing and calculated data of multiple systems in long term.
This data system can be utilized to share data among systems, analyze past data.
It is assumed that data is transferred from on-board data systems to off-board data systems in a stable communication environment such as a wired environment.

### Data Flow Diagram
```mermaid
flowchart TD
    subgraph Onboard
        sensor([Sensor])
        camera([Caemra])
        vms[VMS]
        subgraph sub1 [Onboard server with Realtime Data System]
          c1[Measurement container]
          c2[Analysis container]
          c3[Visualization container]
          dashboard1([Dashboard for onboard])
        end
        subgraph sub2 [Onboard server with Onbaord Data System]
          direction TB
          c3'[Visualization container]
          dashboard1'([Dashboard for onboard])
        end
        subgraph sub3 [Onboard server for offline]
          c4[Analysis container]
　　　　　　　　　　　　　　　　end
        subgraph sub4 [Onboard Data System]
          db2[(Onboard data strage)]
          db1[(Onboard database)]
        end  
    end
    subgraph Offboard
        subgraph sub5 [Offboard Data System]
          db3[(Offboard database)]
          db4[(Offboard data strage)]
        end
        subgraph sub6 [Offboard server]
          c5[Analysis container]
　　　　　　　　　　　　　　　　end
        subgraph sub7 [Offboard server]
          direction TB
          c6[Visualization container]
          dashboard2([Dashboard for offboard])
　　　　　　　　　　　　　　　　end
    end

    sub1 -.switch.- sub2
    sensor ==> c1
    c1 ==> c2
    c2 ==> c3
    c3 ==> dashboard1
    c1 --> db1
    db1 --> c4
    db2 --> c4
    c4 --> db1
    camera ==> vms
    vms ==> sub1
    vms --> db2
    sub4 --> sub2
    c3' --> dashboard1'
    Onboard -.Transfer data at port.-> Offboard
%%    db1 -.Transfer at port.-> db3
%%    db2 -.Transfer at port.-> db4
    db3 --> c5
    db4 --> c5
    c5 --> db3
    sub5 --> sub7
    c6 --> dashboard2
```

## Data Category

### Configs
Text files (YAML format)
- **project config**: Configuration data about the whole project.
- **service config**: Configuration data about the one service.

### Static data
RDBMS (PostgreSQL)
- **000_service_metadata**: Metadata of the service.
- **010_time_series_metadata**: Metadata of the time series data.
- **011_time_series_structural_models**: Correspondence between the time series data and the structural models.
- **013_time_series_sensors**: Correspondence between the time series data and the sensors.
- **020_instance_metadata**: Metadata of the model instances.
- **021_instance_inputs**: Metadata of the inputs to the model instance.
- **022_instance_outputs**: Metadata of the outputs from the model instance.
- **030_sensor_metadata**: Metadata of the sensors.
- **032_sensors_structural_models**: Correspondence between the sensors and the structural models.
- **040_structural_model_metadata**: Metadata of the structural models.

Text files (CSV format)
- **012_time_series_structural_model_connections**: Connection data between the time series data and the structural model.
- **031_sensors**: Entities of sensors.
- **033_sensor_structural_model_connections**: Connection data between the sensor and the structural model.
- **041_structural_models**: Entities of structural models. (e.g. fe_node, fe_elem, graph_node, graph_edge, eigen_value, eigen_vector...)

### Dynamic data
RDBMS (PostgreSQL)
- **001_time_series_batch_metadata**: Metadata of the batch of the time series data.
- **002_time_series_batch_dependencies**: Dependencies among the batch of the time series data.

TSDBMS (InfluxDB, can be exported in the text files (csv format))
- **time_series**:  Time series data which is the results of i-SAS Subpackages.

## Directory structure

Project repository
```
/i-SAS_project-{project_name}  # Managed on GitHub
 ├─ development/
 │  ├─ cfg/
 │  │  └─ service.yml
 │  └─ ...
 └─ system/
    ├─ project_base/
    │  ├─ cfg/
    │  │  └─project.yml
    │  └─ ...
    └─ ...
```

Datadrive (in the Docker container)
```
/root/datadrive/  # Managed on data strage
 ├─ static_data/
 │  ├─ 012_time_series_structural_model_connections/
 │  │  ├─ {data_name}_{structural_model_name}.csv
 │  │  └─ ...
 │  ├─ 031_sensors/
 │  │  ├─ {sensor_name}.csv
 │  │  └─ ...
 │  ├─ 033_sensor_structural_model_connections/
 │  │  ├─ {sensor_name}_{structural_model_name}.csv
 │  │  └─ ...
 │  ├─ 041_structural_models/
 │  │  ├─ {structural_model_name}_{component_name}.csv
 │  │  └─ ...
 │  ├─ external_files/
 │  │  └─ ...
 │  └─ init_rdb/  # initial data files to be uploaded to RDBMS
 │     ├─ 000_service_metadata.csv
 │     ├─ 010_time_series_metadata.csv
 │     ├─ 011_time_series_structural_models.csv
 │     ├─ 013_time_series_sensors.csv
 │     ├─ 020_instance_metadata.csv
 │     ├─ 021_instance_inputs.csv
 │     ├─ 022_instance_outputs.csv
 │     ├─ 030_sensor_metadata.csv
 │     ├─ 032_sensor_structural_models.csv
 │     └─ 040_structural_model_metadata.csv
 └─ dynamic_data/
    ├─ init_rdb/  # initial data files to be uploaded to RDBMS
    │  ├─ 001_time_series_batch_metadata.csv
    │  └─ 002_time_series_batch_dependencies.csv
    ├─ init_tsdb/  # initial data files to be uploaded to TSDBMS
    │  ├─ {data_name}.csv
    │  └─ ...
    └─ exported_time_series/  # exported data
       ├─ {data_name}.csv
       └─ ...
```

## Entity-relationship Diagram
### RDBMS of static data
```mermaid
erDiagram
    t000["000_service_metadata"] {
        VARCHAR(255) service_name PK
    }
    t001["001_time_series_batch_metadata"] {
        VARCHAR(255) id PK
        VARCHAR(255) service_name FK
        TIMESTAMP batch_timestamp
    }
    t002["002_time_series_batch_dependencies"] {
        INT id PK
        VARCHAR(255) batch_id FK
        VARCHAR(255) dependent_batch_id FK
    }
    t010["010_time_series_metadata"] {
        VARCHAR(255) data_name PK
        VARCHAR(255) coord_sys
    }
    t011["011_time_series_structural_models"] {
        INT id PK
        VARCHAR(255) data_name FK
        VARCHAR(255) structural_model_name FK
        VARCHAR(255) component_name
    }
    t013["013_time_series_sensors"]{
        INT id PK
        VARCHAR(255) data_name FK
        VARCHAR(255) sensor_name FK
    }
    t020["020_instance_metadata"]{
        VARCHAR(255) instance_name PK
        VARCHAR(255) model_name
        VARCHAR(255) service_name FK
    }
    t021["021_instance_inputs"]{
        INT id PK
        VARCHAR(255) instance_name FK
        VARCHAR(255) data_name FK
    }
    t022["022_instance_outputs"]{
        INT id PK
        VARCHAR(255) instance_name FK
        VARCHAR(255) data_name FK
    }
    t030["030_sensor_metadata"]{
        VARCHAR(255) sensor_name PK
        BOOLEAN locational
        BOOLEAN directional
    }
    t032["032_sensors_structural_models"]{
        INT id PK
        VARCHAR(255) sensor_name FK
        VARCHAR(255) structural_model_name FK
        VARCHAR(255) component_name
    }
    t040["040_structural_model_metadata"]{
        VARCHAR(255) structural_model_name PK
        VARCHAR(255) model_type
    }

    t000 ||--|{ t001 : allows
    t001 ||--o{ t002 : "contains, allows"
    t000 ||--|{ t020 : allows
    t010 ||--o{ t011 : contains
    t010 ||--o| t013 : contains
    t020 ||--o{ t021 : contains
    t020 ||--o{ t022 : contains
    t030 ||--o{ t032 : contains
    t010 ||--o{ t021 : allows
    t022 ||--|| t010 : belongs
    t030 ||--o{ t013 : allows
    t040 ||--o{ t011 : allows
    t040 ||--o{ t032 : allows
```

# Details

## Config

### project config [Text file (YAML format)]
Configuration data about the whole project.
- Path: `{project_repository}/system/project_base/cfg/project.yml`

*Example*

```yaml

```

### service config [Text file (YAML format)]
Configuration data about the one service.
- Path: `{project_repository}/development/cfg/service.yml`

*Example*

```yaml

```

## Static Data
### 000_service_metadata [RDBMS]
Metadata of the service.

Key | Desclipsion
--- | ---
service_name | The name of the service.

*Example*

service_name |
--- |
measurement |
analysis |


### 001_time_series_batch_metadata [RDBMS]
Metadata of the batch of the time series data.

Key | Desclipsion
--- | ---
id | Unique ID. {service_name}_{batch_timestamp}
service_name | A name of the service calculating the batch.
batch_timestamp | The timestamp of the batch.

id | service_name | batch_timestamp
--- | --- | ---
measurement_xx | measurement | xx
analysis_yy | analysis | yy
analysis_zz | analysis | zz

### 002_time_series_batch_dependencies [RDBMS]
Dependencies among the time series data.

Key | Desclipsion
--- | ---
id | Unique ID.
batch_id | ID of the target batch.
dependent_batch_id | ID of a batch the target batch depending on.

*Example*

id | batch_id | dependent_batch_id
--- | --- | ---
1 | analysis_yy | measurement_xx
2 | analysis_zz | measurement_xx

### 010_time_series_metadata [RDBMS]
Metadata of the time series data.

Key | Desclipsion
--- | ---
data_name | The name of the time series data.
coord_sys | A name of the coordinate system of the time series data.

*Example*

data_name | sensor_name | coord_sys
--- | --- | ---
rosette_strain | rosette | local
acceleration | accelerometer | global

### 011_time_series_structural_models [RDBMS]
Correspondence between the time series data and the structural models.

Key | Desclipsion
--- | ---
id | Unique ID.
data_name | A name of the time series data.
structural_model_name | A name of the structural model according to the time series data.
component_name | A name of the strcutural model component.

*Example*

id | data_name | structural_model_name | component_name
--- | --- | --- | ---
1 | rosette_strain | model_ship | fe_elem
2 | acceleration | model_ship | fe_node

### 012_time_series_structural_model_connection [Text file (CSV format)]
Connection data between the time series data and the structural model.
- Path: `/root/datadrive/static_data/012_time_series_structural_model_connections/{data_name}_{structural_model_name}.csv`

*Example*

data_id | fe_elem_id | r1 | r2 | r3
-- | -- | -- | -- | --
1 | 10 | 0 | 0 | 1
2 | 10 | 0 | 0 | -1
3 | 11 | 0 | 0 | 1

- `fe_elem_id` depends on structural model component (e.g. `fe_node_id`) according to the time series data.
- `r1`, `r2`, and `r3` are optional.

### 013_time_series_sensors [RDBMS]
Correspondence between the time series data and the sensors.

Key | Desclipsion
--- | ---
id | Unique ID. (PRIMARY KEY)
data_name | A name of the time series data.
sensor_name | A name of the sensor according to the time series data.

*Example*

id | data_name | sensor
--- | --- | ---
1 | rosette_strain | rosette
2 | acceleration | accelerometer

### 020_instance_metadata [RDBMS]
Metadata of the model instances.

Key | Desclipsion
--- | ---
instance_name | The name of the model instance.
model_name | A name of the model.

*Example*

instance_name | model_name
--- | ---
tank_sensor_a | point_sensor
tank_sensor_b | point_sensor
analysis_a | iFEM

### 021_instance_inputs [RDBMS]
Metadata of the inputs to the model instance.

Key | Desclipsion
--- | ---
id | Unique ID.
instance_name | A name of the model instance.
data_name | A name of the time series data, inputting to the model instance.

*Example*

instance_name | data_name
--- | ---
analysis_a | rosette_strain
analysis_a | acceleration

### 022_instance_outputs [RDBMS]
Metadata of the outputs from the model instance.

Key | Desclipsion
--- | ---
id | Unique ID.
instance_name | A name of the model instance.
data_name | A name of the time series data, outputting from the model instance.

*Example*

instance_name | data_name
--- | ---
analysis_a | analysed_stress
analysis_a | analysed_displacement

### 030_sensor_metadata [RDBMS]
Metadata of the sensors.

Key | Desclipsion
--- | ---
sensor_name | The name of the sensor.
locational | A flag if the sensor is locational.
directional | A flag if the sensor is directional.

*Example*

sensor_name | locational | directional
-- | -- | --
rosette | True | False
accelerometer | True | True


### 031_sensor [Text file (CSV format)]
Entities of sensors.
- Path: `/root/datadrive/static_data/031_sensors/{sensor_name}.csv`

*Example*

sensor_id | x | y | z | direction_x | direction_y | direction_z 
-- | -- | -- | -- | -- | -- | --
1 | 0 | 0 | 0 | 1 | 0 | 0
2 | 1 | 0 | 0 | 1 | 1 | 0

- `x`, `y`, and `z` are optional. They are valid with the locational sensor.
- `direction_x`, `direction_y`, and `direction_z` are optional. They are valid with the directional sensor.

### 032_sensors_structural_models [RDBMS]
Correspondence between the sensors and the structural models.

Key | Desclipsion
--- | ---
id | Unique ID.
sensor_name | A name of the sensor.
structural_model_name | A name of the structural model according to the sensor.
component_name | A name of the structural model component.

*Example*

sensor_name | structural_model_name | component_name
-- | -- | --
test_sensor | model_ship | fe_elem

### 033_sensor_structural_model_connections [Text file (CSV format)]
Connection data between the sensor and the structural model.
- Path: `/root/datadrive/static_data/033_sensor_structural_model_connections/{sensor_name}_{structural_model_name}.csv`

*Example*

sensor_id | fe_elem_id | r1 | r2 | r3
-- | -- | -- | -- | --
1 | 10 | 0 | 0 | 1
2 | 10 | 0 | 0 | -1
3 | 11 | 0 | 0 | 1

- `fe_elem_id` depends on structural model component (e.g. `fe_node_id`) according to the time series data.
- `r1`, `r2`, and `r3` are optional.

### 040_structural_model_metadata [RDBMS]
Metadata of the structural models.

Key | Desclipsion
--- | ---
structural_model_name | The name of the structural model. (PRIMARY KEY)
model_type | A type of the model.

*Example*

structural_model_name | model_type
-- | --
beam | fe

### 041_structural_models [Text file (CSV format)]
Entities of structural models. (e.g. fe_node, fe_elem, graph_node, graph_edge, eigen_value, eigen_vector...)
- Path: `/root/datadrive/static_data/041_structural_models/{structural_model_name}_{component_name}.csv`

#### point_cloud

*Example*

point_id | x | y | z | ...
-- | -- | -- | -- | --
1 | 0 | 0 | 0 | ...
2 | 1 | 0 | 0 | ...
3 | 0 | 1 | 0 | ...

#### eigen
eigenvalue

*Example*

mode | eigenvalue
-- | -- 
vartical_1 | 4.278427
vartical_2 | 8.957994
vartical_3 | 13.98767
... | ...

eigen_vector_{mode}

*Example*

fe_elem_id | strain_x | strain_y 
-- | -- | --
1 | -0.00018 | 0.00016
2 | -0.0001 | 0.000109
3 | -0.00012 | 0.00015
... | ... | ... 

#### fe
fe_node

*Example*

fe_node_id | x | y | z | ...
-- | -- | -- | -- | --
1 | 0 | 0 | 0 | ...
2 | 1 | 0 | 0 | ...
3 | 0 | 1 | 0 | ...
4 | 1 | 1 | 0 | ...

fe_elem

*Example*

fe_elem_id | elem_type | node_num | r3 | youngs_modulus | poissons_ratio | density | yield_stress | ...
-- | -- | -- | -- | -- | -- | -- | -- | --
1 | iQS4 | 4 | 0 | 206000 | 0.3 | 7.85e-9 | 315 | ...

fe_connection

*Example*

fe_connection_id | fe_node_id | fe_elem_id | fe_node_order | thickness
-- | -- | -- | -- | --
1 | 1 | 1 | 1 | 0.1
2 | 2 | 1 | 2 | 0.1
3 | 3 | 1 | 3 | 0.1
4 | 4 | 1 | 4 | 0.1

fe_constraint

*Example*

fe_constraint_id | fe_node_id | coord_sys | component | constraint 
-- | -- | -- | -- | -- 
1 | 1 | global | x | 0
2 | 1 | global | y | 0
3 | 1 | global | z | 0
4 | 1 | global | rotation_x | 0
5 | 1 | global | rotation_y | 0
6 | 1 | global | rotation_z | 0
7 | 2 | global | x | 0
8 | 2 | global | y | 0
9 | 2 | global | z | 0
10 | 2 | global | rotation_x | 0
11 | 2 | global | rotation_y | 0
12 | 2 | global | rotation_z | 0


#### graph
graph_node

*Example*

graph_node_id | x | y | z | ...
-- | -- | -- | -- | --
1 | 0 | 0 | 0 | ...
2 | 1 | 0 | 0 | ...

graph_edge

*Example*

graph_edge_id | connection1 | connection2 | ...
-- | -- | -- | -- 
1 | 1 | 2 | ...


## Dynamic Data

### time_series_data [TSDBMS]
Time series data which is the results of i-SAS Subpackages.

*Example*

time | batch_id | service_name | batch_timestamp | data_id |...
--- | --- | --- | --- | --- | ---
yyyyMMdd_HHmmss | measurement_yyyyMMdd_HHmmss | measurement | yyyyMMdd_HHmmss | 100 | ...
yyyyMMdd_HHmmss | measurement_yyyyMMdd_HHmmss |  measurement | yyyyMMdd_HHmmss | 101 | ...

- `time` is a measurement or analysis time
- `batch_id`, `service_name` and `batch_timestamp` are tags.