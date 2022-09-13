# Static data

Static data is a data which is set at once before running call process.

There are four static data in i-SAS.
1. **time_series_metadata**: Metadata according to time series data.
2. **instance_metadata**: Metadata according to model instance.
3. **sensors**: Entities and metadata about sensors. 
4. **structural_models**: Entities and metadata about structural models. 

## 1. time_series_metadata

### time_series_metadata (dict)

| key | value type | description |
| :--- | :--- | :---|
| data name (str) | dict | Meatadata of the time series data. |
|...|...|...|

### time_series_metadata[data_name] (dict)

| key | value type | description |
| :--- | :--- | :---|
| 'metadata' | dict | Metadata of the time series data. |
| 'connections' | dict | Connection data between the time series data and structural models. |

### time_series_metadata[data_name]['metadata'] (dict)

| key | value type | description |
| :--- | :--- | :---|
| 'sensor_name' | str (optional) | A name of the sensor by which the time series data was measured. |
| 'coord_sys' | str | A name of coordinate system in which the time series data was defined. |
| 'structural_model_names' | List[str] (optional) | A list of the names of the structural models in which the time series data was calculated. | 
| 'model_component_types' | List[str] (optional) | A list of the component types of the strctural model accroding to the time series data. The order is accrding to 'structural_model_names'. |
| 'r1s' | List[float] (optional) | A list of the r1 parameter of the structural model according to the time series data. The order is accrding to 'structural_model_names'. |
| 'r2s' | List[float] (optional) | A list of the r2 parameter of the structural model according to the time series data. The order is accrding to 'structural_model_names'. |
| 'r3s' | List[float] (optional) | A list of the r3 parameter of the structural model according to the time series data. The order is accrding to 'structural_model_names'. |

### time_series_metadata[data_name]['connections'] (dict)

| key | value type | description |
| :--- | :--- | :---|
| structural model name (str) | pandas.DataFrame | Connection data between the time series data and the structural model. |
|...|...|...|

### time_series_metadata[data_name]['connections'][structural_model_name] (pandas.DataFrame)

Example.

| data id | fe_elem_id | r1 | r2 | r3 |
| -- | -- | -- | -- | --
| 1 | 1641 | 0.0 | 0.0 | -1.0 | 
| 2 | 1721 | 0.0 | 0.0 | -1.0 |
| 3 | 1801 | 0.0 | 0.0 | 1.0 |
| 4 | 1881 | 0.0 | 0.0 | 1.0 |
|...|...|...|...|...|


## 2. instance_metadata

### instance_metadata (dict)

| key | value type | description |
| :--- | :--- | :---|
|  instance name (str) | dict | Metadata |
|...|...|...|

### instance_metadata[instance_name] (dict)

| key | value type | description |
| :--- | :--- | :---|
| 'model_name' | str | A name of the model from which the instance was constructed. |
| 'input_data_names' | List[str] | A list of time series data names which is one of the inputs to the instance |
| 'output_data_names' | List[str] | A list of time series data names which is one of the outputs from the instance |

## 3. sensors

| key | value type | description |
| :--- | :--- | :---|
|  sensor_name (str) | dict | Entities and metadata of the sensor.  |
|...|...|...|

## 4. structural_models

# Dynamic data (time series data)

Dynamic data is a data which is updated in call process.


### **sensor**(dict)
| key | value | description |
| :--- | :--- | :---|
| 'locational' |  bool  | whether sensor has locational information or not |
|'directional'| bool | whether sensor has directional information or not |
|'sensor'| [sensor_{sensor_name}(pandas.DataFrame)](https://github.com/i-SAS/i-SAS_documentation/wiki/Data-on-Python#sensor_sensor_namepandasdataframe) | information of each sensor point |


### **sensor_{sensor_name}**(pandas.DataFrame)
_example(direction_x-z is optional)_
| data_id| x | y | z | direction_x | direction_y | direction_z |
| :--- | :--- | :--- | :--- | :--- | :--- | :--- |
| 1 | 0 | 0 | 0 | 1 | 0 | 0 |
| 2 | 1 | 0 | 0 | 1 | 1 | 0 |
| 3 | 2 | 0 | 0 | 1 | 0 | 0 |
|...|...|...|...|...|...|...|

---

### **structural_models**(dict)
| key | value | description |
| :--- | :--- | :---|
|  structural model name (str) |  [structural model (dict)](https://github.com/i-SAS/i-SAS_documentation/wiki/Data-on-Python#structural-modeldict)  |  information about structural models |
|...|...|...|


### **structural model**(dict)
| key | value | description |
| :--- | :--- | :---|
| 'model_type'| str | model type of structural model |
| 'fe_node' | [fe_node (pandas.DataFrame)](https://github.com/i-SAS/i-SAS_documentation/wiki/Data-on-Python#fe_nodepandasdataframe) | node information of structural model |
| 'fe_elem' | [fe_elem (pandas.DataFrame)](https://github.com/i-SAS/i-SAS_documentation/wiki/Data-on-Python#fe_elempandasdataframe) | element information of structural model |
| 'fe_connection' | [fe_connection (pandas.DataFrame)](https://github.com/i-SAS/i-SAS_documentation/wiki/Data-on-Python#fe_connectionpandasdataframe) | node connection information of structural model |
| 'fe_constraint' | [fe_constraint (pandas.DataFrame)](https://github.com/i-SAS/i-SAS_documentation/wiki/Data-on-Python#fe_constraintpandasdataframe) | constraint information of structural model |


### **fe_node**(pandas.DataFrame)
_example_
fe_node_id | x | y | z | ...
-- | -- | -- | -- | --
1 | 0 | 0 | 0 | ...
2 | 1 | 0 | 0 | ...
3 | 0 | 1 | 0 | ...
4 | 1 | 1 | 0 | ...
...|...|...|...|...
### **fe_elem**(pandas.DataFrame)
_example_
fe_elem_id | elem_type | node_num | r3 | youngs_modulus | poissons_ratio | density | yield_stress | ...
-- | -- | -- | -- | -- | -- | -- | -- | -- |
1 | iQS4 | 4 | 0 | 206000 | 0.3 | 7.85e-9 | 315 |...
...|...|...|...|...|...|...|...|...


### **fe_connection**(pandas.DataFrame)
_example_
fe_connection_id | fe_node_id | fe_elem_id | thickness
-- | -- | -- | --
1 | 1 | 1 | 0.1
2 | 2 | 1 | 0.1
3 | 3 | 1 | 0.1
4 | 4 | 1 | 0.1
...|...|...|...


### **fe_constraint**(pandas.DataFrame)
_example_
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
...|...|...|...|...
---


### **time_series**(pandas.DataFrame)
_example(columns is data_id)_
| time(UNIX time) | 1 | 2 | 3 | 4 | 5 | ...
| :--- | :--- |:--- | :--- |:--- |:--- | ---
| . | 1 | 1 | 1 | 1 | 1 | ...
| . | 2 | 0 | 0 | 0 | 0 | ...
| . | 0 | 0 | 0 | 0 | 0 | ...
|...|...|...|...|...|...|...