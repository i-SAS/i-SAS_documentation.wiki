### **output_metadata**(dict)
| key | value | description |
| :--- | :--- | :---|
| data name (str) | [metadata](https://github.com/i-SAS/i-SAS_documentation/wiki/Data-Structure-on-Python#metadatadict) | meatadata |
|...|...|...|


### **metadata**(dict)
| key | value | description |
| :--- | :--- | :---|
| 'instance_name' (str) | str | A name of instance to output the data |
| 'sensor_name' (str) | str | A name of sensor corresponding to the data |
| 'structural_models' (str) | [structural_model_data_connections]() | A list of structural models corresponding to the data |
| 'coord_sys' (str) | str | A coordinate system of the data |


### **structural_model_data_connections**(list)
| index | value | description |
| :--- | :--- | :---|
| 0 | structural model name (str) | A connection of structural model and data |
|...|...|...|

_example_
| data_name| instance name | sensor name | structural model name | coord sys |
| :--- | :--- | :--- | :--- | :--- |
| rosette_strain_x | sensor_simulator | rosette | beam | local |
| rosette_strain_y | sensor_simulator | rosette | beam | local |
| rosette_strain_xy | sensor_simulator | rosette | beam | local |


### **structural_model_connections**(dict)
| key | value | description |
| :--- | :--- | :---|
|  (data name, structural model name) (tuple) |  [structural_model_connection](https://github.com/i-SAS/i-SAS_documentation/wiki/Data-Structure-on-Python#structural_model_connection_data_name_structural_model_namepandasdataframe)  |  information about connection of structural models with each elements |
|...|...|...|

### **structural_model_connection_{data_name}_{structural_model_name}**(pandas.DataFrame)
_example_
data id | fe_node_id | r1 | r2 | r3 |
-- | -- | -- | -- | --
1 | 1641 | 0.0 | 0.0 | -1.0 | 
2 | 1721 | 0.0 | 0.0 | -1.0 |
3 | 1801 | 0.0 | 0.0 | 1.0 |
4 | 1881 | 0.0 | 0.0 | 1.0 |
...|...|...|...|...|
---


### **instances**(dict)
| key | value | description |
| :--- | :--- | :---|
|  instance_name (str) |  [instance(dict)](https://github.com/i-SAS/i-SAS_documentation/wiki/Data-on-Python#instancedict)  |  information about instances|
|...|...|...|


### **instance**(dict)
| key | value | description |
| :--- | :--- | :---|
| 'model_name' | str | model name |
| 'data_connections' | [instance_data_connection(pandas.DataFrame)](https://github.com/i-SAS/i-SAS_documentation/wiki/Data-on-Python#instance_data_connectionslist) | list of connection of instance name and data name |


### **instance_data_connections**(list)
| index | value | description |
| :--- | :--- | :---|
| 0 | data name (str) | connection of instance name and data name |
|...|...|...|


---
### **sensors**(dict)
| key | value | description |
| :--- | :--- | :---|
|  sensor_name (str, list[str]) |  [sensor(dict)](https://github.com/i-SAS/i-SAS_documentation/wiki/Data-on-Python#sensordict) |  information about sensors |
|...|...|...|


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
| 'fe_node' | [fe_node(pandas.DataFrame)](https://github.com/i-SAS/i-SAS_documentation/wiki/Data-on-Python#fe_nodepandasdataframe) | node information of structural model |
| 'fe_elem' | [fe_elem(pandas.DataFrame)](https://github.com/i-SAS/i-SAS_documentation/wiki/Data-on-Python#fe_elempandasdataframe) | element information of structural model |
| 'fe_connection' | [fe_connection(pandas.DataFrame)](https://github.com/i-SAS/i-SAS_documentation/wiki/Data-on-Python#fe_connectionpandasdataframe) | node connection information of structural model |
| 'fe_constraint' | [fe_constraint(pandas.DataFrame)](https://github.com/i-SAS/i-SAS_documentation/wiki/Data-on-Python#fe_constraintpandasdataframe) | constraint information of structural model |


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