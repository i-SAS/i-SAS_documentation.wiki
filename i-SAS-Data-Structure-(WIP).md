# Overview
## Range of i-SAS Data

"i-SAS Data" is defined as entities of the information that is retained on i-SAS project repository or database and imported and exported by i-SAS programs in executing a project.

Examples of "i-SAS Data"
- Measured value by sensor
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

- **Text file**: configuration file prepared by users, or external data.
- **Database**: data which is generated and used by i-SAS

i-SAS also supports csv files used instead of databases.

## Database Operation
### Database Type
We use properly three database at DT-project.

#### 1. Temporal Data
Temporal Data is used realtime streaming between containers.
Accumulated data is all deleted every iteration.

#### 2. Onboard Database
Retain sensing data while the communication environment is not enough.

#### 3. Online Database
Retain sensing and calculated data of multiple systems in long term.
This database is used to share data among systems, to analyze past data, and to predict.
Migration from Onboard Database to Online Database is assumed to conducted by wired environment on ground basically.


### Input and Output of Each Module
module | input | output
-- | -- | --
SS | - | 1 and 2
SA | 1 | 2
DA | 2 or 3 | 2 or 3
GUI | 2 or 3 | -

### Operational Important Point 
- Switch a table appropriate time according to sampling rate
- Index to data which is referenced repeatedly
- create query examining closely
- Only small letters can be used in names of database, tables and columns (Available letter: a-z, 0-9, _)

**reference**
[SQL Anti Pattern Diagonal Reading](https://qiita.com/mizunokura/items/90c11a209b4cdeb56a49)

## File Composition of Project Docker environment
```project
root/
├ datadrive/  # on drive
│ ├ data/  # corresponding with static database
│ │ ├ 010.csv (output_metadata)
│ │ ├ 011.csv (structural_model_connections)
│ │ ├ 012_{data_name}_{structural_model_name}.csv (structural_model_connection)
│ │ ├ ...
│ │ ├ 020.csv (instances)
│ │ ├ 021.csv (instance_input_data_connections)
│ │ ├ ...
│ │ ├ 030.csv (sensors)
│ │ ├ 031.csv (sensor_{sensor_name})
│ │ ├ ...
│ │ ├ 040.csv (structural_models)
│ │ ├ 041_{structural_model_name}.csv
│ │ └ ...
│ └ time_series/  # corresponding with dynamic database
│   ├ {data_name}
│   └ ...
└ {project_name}/  # on github
  ├ cfg/
  │ ├ project.cfg
  │ ├ {package_name}.cfg
  │ └ ...
  └ ...
```
Policy: Do not manage large size data in git.

# Data
## Data Classification
i-SAS Data belong to either of the classifications below.

### Static data
- **config**
configuration file groups about i-SAS which are managed on github
- **010 (output_metadata)**
Information about each measurement and calculated data
- **011 (structural_model_connections)**
Information about connections between output data and structural models
- **012 (structural_model_connection)**
Information about values of output data corresponds to a point in each structural model
- **020 (instances)**
Information about instance and class names which are used on measurement and analysis
- **021 (instance_input_data_connections)**
Information about connections between instance names and input data
- **030 (sensors)**
Information about each sensor
- **031 (sensor_{sensor_name})**
Locations about each sensor
- **040 (structural_models)**
Information about each structural model and model_type
- **041 (structural_model)**
Information about each structural model (e.g. fe_node, fe_elem, graph_node, graph_edge, eigen_value, eigen_vector...)

### Dynamic data
- **{data_name}**
output of data_name (Sensing System, Structural Analysis, and Database Analysis)


## Data Details
### config
- form: text file
- format: yaml

#### project.cfg
describe configuration about the whole project
- position: `/root/{project_name}/data/cfg/project.cfg`

**existence of config of each project**

file | SA | DA | OP | DT
-- | -- | -- | -- | --
database | - | - | - | ✔
sensing_system | ✔ | ✔ | ✔ | ✔
structural_analysis | ✔ | - | ✔ | ✔
database_analysis | - | ✔ | ✔ | ✔
optimization | - | - | ✔ | ✔
gui | - | - | - | ✔

```yaml
version: 0.0.1

project_name: {project_name}

database:
    temporal_database:
        database_num: 2
        database: 
            {project_name}_temporal-db_{sa_name1}:
            {project_name}_temporal-db_{sa_name2}:
    onboard_databse:
        database: 
            {project_name}_onboard-db:
                table_switch_interval: 600
                upload_interval: 3600
    online_database:
        database: 
            {project_name}_online-db:

sensing_system:
    ss_container_num: 5
    sensor_containers:
        weather-report:
            type: nonlocational-nondirectional
            sampling_rate: 1/3600
            datavase_to_use:
                {project_name}_onboard-db
        marker:
            type: locational-nondirectional
            sampling_rate: 10
            datavase_to_use:
                {project_name}_temporal-db_{sa_name1}
                {project_name}_onboard-db
        rosette:
            type: locational-nondirectional
            sampling_rate: 10
            datavase_to_use:
                {project_name}_temporal-db_{sa_name1}
                {project_name}_onboard-db
        strain-gauges:
            type: locational-directional
            sampling_rate: 10
            datavase_to_use:
                {project_name}_temporal-db_{sa_name1}
                {project_name}_onboard-db
        ofdr:
            type: locational-directional
            sampling_rate: 10
            datavase_to_use:
                {project_name}_temporal-db_{sa_name2}
    output: sensing_system_output

structural_analysis:
    external_structural_model:
        plate_fe:
            type: fe
    sa_container_num: 2
    sa_containers:
        {sa_name1}:
            temporal_database_to_use: {project_name}_temporal-db_{sa_name1}
        {sa_name2}:
            temporal_database_to_use: {project_name}_temporal-db_{sa_name2}
    output: structural_analysis_output

database_analysis:

optimization:

gui:

# TBD
```
#### `{package_name}.cfg`
Describe configuration about each subpackage 
- Path: `/root/{project_name}/data/cfg/{package_name}.cfg`
``` yaml
version: 0.0.1

package_name: {package_name}

# Different Depend on Subpackages
```

### 010 (output_metadata)
Form | Format | Path
-- | -- | --
text file | csv | `/root/datadrive/{project_name}/data/010.csv`
database | table | `010`

*Example*

data_name | instance_name | sensor_name | coord_sys
-- | -- | -- | --
rosette_strain_x | tank_test | rosette | local
rosette_strain_y | tank_test | rosette | local
rosette_strain_xy | tank_test | rosette | local
acceleration_x | tank_test | accelerometer | global
acceleration_y | tank_test | accelerometer | global
acceleration_z | tank_test | accelerometer | global


### 011 (structural_model_connections)
Form | Format | Path
-- | -- | --
text file | csv | `/root/datadrive/{project_name}/data/011.csv`
database | table | `011`

*Example*

data_name | structural_model_name 
-- | --
rosette_strain_x | model_ship
rosette_strain_y | model_ship
rosette_strain_xy | model_ship
acceleration_x | model_ship
acceleration_y | model_ship
acceleration_z | model_ship


### 012_{data_name}_{structural_model_name} (structural_model_connection)
Form | Format | Path
-- | -- | --
textfile | csv | `/root/datadrive/{project_name}/data/012_{data_name}_{structural_model_name}.csv`
database | table | `012_{data_name}_{structural_model_name}`

*Example*

data_id | model_point_id (e.g. fe_elem_id) | r1 | r2 | r3
-- | -- | -- | -- | --
1 | 10 | 0 | 0 | 1
2 | 10 | 0 | 0 | -1
3 | 11 | 0 | 0 | 1

<font color='red'>

※ r1, r2, r3 : if model_point_id is fe_elem_id(if False then this columns are not exist)

</font>


### 020 (instances)
Form | Format | Path
-- | -- | --
textfile | csv | `/root/datadrive/{project_name}/data/020.csv`
database | table | `020`

*Example*

instance_name | model_name
-- | --
tank_test | point_sensor
tank_test | point_sensor
tank_test | ifem_matlab


### 021 (instance_input_data_connections)
Form | Format | Path
-- | -- | --
textfile | csv | `/root/datadrive/{project_name}/data/021.csv`
database | table | `021`

*Example*

instance_name | data_name
-- | --
tank_test | rosette_strain_x
tank_test | ifem_strain_x


### 030 (sensors)
Form | Format | Path
-- | -- | --
textfile | csv | `/root/datadrive/{project_name}/data/030.csv`
database | table | `030`

*Example*

sensor_name | locational | directional
-- | -- | --
rosette | True | False
accelerometer | True | True


### 031 (sensor_{sensor_name})
Form | Format | Path
-- | -- | --
textfile | csv | `/root/datadrive/{project_name}/data/031_{sensor_name}.csv`
database | table | `031_{sensor_name}`

*Example*

data_id | x | y | z | direction_x | direction_y | direction_z 
-- | -- | -- | -- | -- | -- | --
1 | 0 | 0 | 0 | 1 | 0 | 0
2 | 1 | 0 | 0 | 1 | 1 | 0

<font color='red'>

※ x, y, z : if locational in sensors.csv is True (if False then this columns are not exist)
※ direction_x, direction_y, direction_z : if directional in sensors.csv is True (if False then this columns are not exist)
</font>


### 040 (structural_models)
Form | Format | Path
-- | -- | --
textfile | csv | `/root/datadrive/{project_name}/data/040.csv`
database | table | `040`

*Example*

structural_model_name | model_type
-- | --
beam | fe


### 041 (structural_model)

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

**041_{structural_model_name}_eigen_vector_{mode}**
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
-- | -- | -- | -- | -- | -- | -- | -- | -- |
1 | iQS4 | 4 | 0 | 206000 | 0.3 | 7.85e-9 | 315 |...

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


### {data_name}
Form | Format | Path
-- | -- | --
textfile | csv | `/root/datadrive/{project_name}/time_serise/{data_name}.csv`
database | table | `{data_name}`

*Example*

time | {data_name}_s | {data_name}_e | data_id |...
-- | -- | -- | -- | --
yyyyMMdd_HHmmss | yyyyMMdd_HHmmss | yyyyMMdd_HHmmss | 100 | ...
yyyyMMdd_HHmmss | yyyyMMdd_HHmmss | yyyyMMdd_HHmmss | 101 | ...

* time : measurement or analysis time
* {data_name}_s : First timestamp of input data of analysis
* {data_name}_e : Last timestamp of input data of analysis