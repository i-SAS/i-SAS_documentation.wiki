# Overview
## Range of i-SAS Data

"i-SAS Data" is defined as entities of the information that is retained on the i-SAS project repository or database and imported and exported by i-SAS programs in executing a project.

Examples of "i-SAS Data"
- Measured value by the sensor
- Finite element model
- Time series data of calculated results
- Package configuration file

Example of NOT "i-SAS Data"
- Source code
- MySQL configuration file
- Python package management file
- Documentation file
- Outputs of function which are not exported to database or file

## i-SAS Data Form

i-SAS Data form is classified into two types as shown below.

- **Text file**: configuration file prepared by users or external data.
- **Database**: data that is generated and used by i-SAS

i-SAS also supports CSV files used instead of databases.

## Database Operation
### Database Type
We use properly three databases for the DT project.

#### 1. Temporal Data
Temporal Data is used in real-time streaming between containers.
Accumulated data is deleted every iteration.

#### 2. On-board Database
Retain sensing data with an unstable network.

#### 3. Off-board Database
Retain sensing and calculated data of multiple systems in long term.
This database is used to share data among systems, analyze past data, and predict.
Migration from Onboard Database to Online Database is assumed to be conducted by a wired environment on the ground.


### Data Architecture
![image](https://user-images.githubusercontent.com/15242380/191055742-f15f1b75-5dc7-485a-86ca-ed1658a4bb1a.png)

## Data Category
### Configs
- **project_config**: Configuration data about the whole project.

### Static data
- **[010] time_series_metadata**: Metadata according to time series data.
- **[011] time_series_structural_models**: Structural model metadata according to time series data.
- **[012] time_series_structural_model_connection**: Connection data between the time series data and the structural model.
- **[020] instance_metadata**: Metadata according to model instances.
- **[021] instance_inputs**: Time series metadata which is the input to the instance.
- **[022] instance_outputs**: Time series metadata which is the output from the instance.
- **[030] sensor_metadata**: Metadata according to sensors.
- **[031] sensor**: Entities of sensors.
- **[032] sensor_structural_models**: Structural model metadata according to sensors.
- **[033] sensor_structural_model_connection**: Connection data between the sensor and the structural model.
- **[040] structural_model_metadata**: Metadata according to structural models.
- **[041] structural_model**: Entities of structural models. (e.g. fe_node, fe_elem, graph_node, graph_edge, eigen_value, eigen_vector...)

### Dynamic data
- **time_series_data**:  Time series data which is the results of i-SAS Sub-packages.

## File Composition of Project (in the Docker Container)
Example using CSV files instead of databases.

```project
/root/
 ├─ datadrive/
 │  ├─ static_data/  # corresponding with static database
 │  │  ├─ 010.csv  # time_series_metadata
 │  │  ├─ 011.csv  # time_series_structural_models
 │  │  ├─ 012_{data_name}_{structural_model_name}.csv  # time_series_structural_model_connection
 │  │  ├─ ...
 │  │  ├─ 020.csv  # instance_metadata
 │  │  ├─ 021.csv  # instance_inputs
 │  │  ├─ 022.csv  # instance_outputs
 │  │  ├─ 030.csv  # sensor_metadata
 │  │  ├─ 031_{sensor_name}.csv  # sensor
 │  │  ├─ ...
 │  │  ├─ 032.csv  # sensor_structural_models
 │  │  ├─ 033_{sensor_name}_{structural_model_name}.csv  # sensor_structural_model_connection
 │  │  ├─ ...
 │  │  ├─ 040.csv  # structural_model_metadata
 │  │  ├─ 041_{structural_model_name}.csv  # structural_model
 │  │  └─ ...
 │  └─dynamic_data/  # corresponding with dynamic database
 │     ├─ {data_name}.csv  # time_series_data
 │     └─ ...
 └─ {project_name}/  # on GitHub
    ├─ cfg/
    │  └─ {package_name}.yml  # project_config
    └─ ...
```

# Data Details

## Config

### {project_name}.yml
Configuration data about the whole project.

Form | Format | Path
-- | -- | --
text file | yaml | `/root/workspace/cfg/{project_name}.yml`

*Example*

```yaml
INTERFACE:
  STREAMING:
    EXPORT_QUEUE_MAXSIZE:
  SIMULATE_STREAMING:
    SLEEP_TIME: 1  # sec
    LOOP: False  # bool
    START_TIMESTAMP: 1587772800  # sec
    END_TIMESTAMP: 1587772812  # sec
    INTERVAL: 1  # sec

SUBPACKAGES:
  analysis_solver_template:
    TEST_KEY_1:
      TEST_KEY_1_2: 1.2
  sensor_controller_template:
    TEST_KEY_1:
      TEST_KEY_1_2: 1.2
  sensor_simulator_template:
    TEST_KEY_1:
      TEST_KEY_1_2: 1.2

# TBD
```

## Static Data

### [010] time_series_metadata
Metadata according to time series data.

Form | Format | Path
-- | -- | --
text file | CSV | `/root/datadrive/{project_name}/static_data/010.csv`
database | table | `010`

*Example*

data_name | sensor_name | coord_sys
-- | -- | --
rosette_strain_x | rosette | local
rosette_strain_y | rosette | local
rosette_strain_xy | rosette | local
acceleration_x | accelerometer | global
acceleration_y | accelerometer | global
acceleration_z | accelerometer | global


### [011] time_series_structural_models
Structural model metadata according to time series data.

Form | Format | Path
-- | -- | --
text file | CSV | `/root/datadrive/{project_name}/static_data/011.csv`
database | table | `011`

*Example*

data_name | structural_model_name | model_component_type | r1 | r2 | r3 
-- | -- | -- | -- | -- | --
rosette_strain_x | model_ship | fe_elem | 0 | 0 | 1
rosette_strain_y | model_ship | fe_elem | 0 | 0 | 1
rosette_strain_xy | model_ship | fe_elem | 0 | 0 | 1
acceleration_x | model_ship | fe_node | | |
acceleration_y | model_ship | fe_node | | |
acceleration_z | model_ship | fe_node | | |

- `r1`, `r2`, and `r3` are optional.

### [012] time_series_structural_model_connection
Connection data between the time series data and the structural model.

Form | Format | Path
-- | -- | --
textfile | csv | `/root/datadrive/{project_name}/static_data/012_{data_name}_{structural_model_name}.csv`
database | table | `012_{data_name}_{structural_model_name}`

*Example*

data_id | fe_elem_id | r1 | r2 | r3
-- | -- | -- | -- | --
1 | 10 | 0 | 0 | 1
2 | 10 | 0 | 0 | -1
3 | 11 | 0 | 0 | 1

- `r1`, `r2`, and `r3` are optional.

### [020] instance_metadata
Metadata according to model instances.

Form | Format | Path
-- | -- | --
textfile | CSV | `/root/datadrive/{project_name}/static_data/020.csv`
database | table | `020`

*Example*

instance_name | model_name
-- | --
tank_test | point_sensor
tank_test | point_sensor
tank_test | ifem_matlab


### [021] instance_inputs
Time series metadata which is the input to the instance.

Form | Format | Path
-- | -- | --
textfile | CSV | `/root/datadrive/{project_name}/static_data/021.csv`
database | table | `021`

*Example*

instance_name | data_name
-- | --
tank_test | rosette_strain_x
tank_test | ifem_strain_x

### [022] instance_outputs
Time series metadata which is the output from the instance.

Form | Format | Path
-- | -- | --
textfile | CSV | `/root/datadrive/{project_name}/static_data/022.csv`
database | table | `022`

*Example*

instance_name | data_name
-- | --
tank_test | rosette_strain_x
tank_test | ifem_strain_x

### [030] sensor_metadata
Metadata according to sensors.

Form | Format | Path
-- | -- | --
textfile | CSV | `/root/datadrive/{project_name}/static_data/030.csv`
database | table | `030`

*Example*

sensor_name | locational | directional
-- | -- | --
rosette | True | False
accelerometer | True | True


### [031] sensor
Entities of sensors.

Form | Format | Path
-- | -- | --
textfile | csv | `/root/datadrive/{project_name}/static_data/031_{sensor_name}.csv`
database | table | `031_{sensor_name}`

*Example*

sensor_id | x | y | z | direction_x | direction_y | direction_z 
-- | -- | -- | -- | -- | -- | --
1 | 0 | 0 | 0 | 1 | 0 | 0
2 | 1 | 0 | 0 | 1 | 1 | 0

- `x`, `y`, and `z` are optional. They are valid with the locational sensor.
- `direction_x`, `direction_y`, and `direction_z` are optional. They are valid with the directional sensor.

### [032] sensor_structural_models
Structural model metadata according to sensors.

Form | Format | Path
-- | -- | --
text file | CSV | `/root/datadrive/{project_name}/static_data/032.csv`
database | table | `032`

*Example*
sensor_name | structural_model_name | model_component_type | r1 | r2 | r3 
-- | -- | -- | -- | -- | --
test_sensor | model_ship | fe_elem | 0 | 0 | 1

- `r1`, `r2`, and `r3` are optional.

### [033] sensor_structural_model_connection
Connection data between the sensor and the structural model.

Form | Format | Path
-- | -- | --
textfile | csv | `/root/datadrive/{project_name}/static_data/033_{sensor_name}_{structural_model_name}.csv`
database | table | `033_{sensor_name}_{structural_model_name}`

*Example*

sensor_id | fe_elem_id | r1 | r2 | r3
-- | -- | -- | -- | --
1 | 10 | 0 | 0 | 1
2 | 10 | 0 | 0 | -1
3 | 11 | 0 | 0 | 1

- `r1`, `r2`, and `r3` are optional.

### [040] structural_model_metadata
Metadata according to structural models.

Form | Format | Path
-- | -- | --
textfile | CSV | `/root/datadrive/{project_name}/static_data/040.csv`
database | table | `040`

*Example*

structural_model_name | model_type
-- | --
beam | fe

### [041] structural_model
Entities of structural models. (e.g. fe_node, fe_elem, graph_node, graph_edge, eigen_value, eigen_vector...)

Form | Format | Path
-- | -- | --
textfile | csv | `/root/datadrive/{project_name}/static_data/041_{structural_model_name}_{model_component_type}.csv`
database | table | `041_{structural_model_name}_{model_component_type}`

#### point_cloud
*Example*

**041_{structural_model_name}_point_cloud**

point_id | x | y | z | ...
-- | -- | -- | -- | --
1 | 0 | 0 | 0 | ...
2 | 1 | 0 | 0 | ...
3 | 0 | 1 | 0 | ...
4 | 1 | 1 | 0 | ...

#### eigen
*Example*

**041_{structural_model_name}_eigenvalue**
mode | eigenvalue
-- | -- 
vartical_1 | 4.278427
vartical_2 | 8.957994
vartical_3 | 13.98767
... | ...

**041_{structural_model_name}\_eigen_vector_{mode}**
fe_elem_id | strain_x | strain_y 
-- | -- | --
1 | -0.00018 | 0.00016
2 | -0.0001 | 0.000109
3 | -0.00012 | 0.00015
... | ... | ... 

#### fe
*Example*

**041_{structural_model_name}_fe_node**

fe_node_id | x | y | z | ...
-- | -- | -- | -- | --
1 | 0 | 0 | 0 | ...
2 | 1 | 0 | 0 | ...
3 | 0 | 1 | 0 | ...
4 | 1 | 1 | 0 | ...

**041_{structural_model_name}_fe_elem**

fe_elem_id | elem_type | node_num | r3 | youngs_modulus | poissons_ratio | density | yield_stress | ...
-- | -- | -- | -- | -- | -- | -- | -- | --
1 | iQS4 | 4 | 0 | 206000 | 0.3 | 7.85e-9 | 315 | ...

**041_{structural_model_name}_fe_connection**

fe_connection_id | fe_node_id | fe_elem_id | thickness
-- | -- | -- | --
1 | 1 | 1 | 0.1
2 | 2 | 1 | 0.1
3 | 3 | 1 | 0.1
4 | 4 | 1 | 0.1

**041_{structural_model_name}_fe_constraint**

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
*Example*

**041_{structural_model_name}_graph_node**

graph_node_id | x | y | z | ...
-- | -- | -- | -- | --
1 | 0 | 0 | 0 | ...
2 | 1 | 0 | 0 | ...

**041_{structural_model_name}_graph_edge**

graph_edge_id | connection1 | connection2 | ...
-- | -- | -- | -- 
1 | 1 | 2 | ...

## Dynamic Data

### time_series_data
Time series data which is results of i-SAS Sub-packages.

Form | Format | Path
-- | -- | --
textfile | csv | `/root/datadrive/{project_name}/dynamic_data/{data_name}.csv`
database | table | `{data_name}`

*Example*

time | {data_name}_s | {data_name}_e | data_id |...
-- | -- | -- | -- | --
yyyyMMdd_HHmmss | yyyyMMdd_HHmmss | yyyyMMdd_HHmmss | 100 | ...
yyyyMMdd_HHmmss | yyyyMMdd_HHmmss | yyyyMMdd_HHmmss | 101 | ...

- `time` is a measurement or analysis time
- `{data_name}_s` is the first timestamp of sensor data used in analysis
- `{data_name}_e` is the last timestamp of sensor data used in analysis