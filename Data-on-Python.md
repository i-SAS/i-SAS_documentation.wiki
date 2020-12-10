### **output_metadata**(pandas.DafaFrame)
_example_
| data_name| instance name | sensor name | structural model name | coord sys |
| :--- | :--- | :--- | :--- | :--- |
| rosette_strain_x | sensor_simulator | rosette | beam | local |
| rosette_strain_y | sensor_simulator | rosette | beam | local |
| rosette_strain_xy | sensor_simulator | rosette | beam | local |


### **sensors**(dict)
| key | value | description |
| :--- | :--- | :---|
|  sensor_name (str, list[str]) |  [sensor(dict)](https://github.com/i-SAS/i-SAS_documentation/wiki/Data-on-Python/_edit#sensordict) |  information about sensors |
|...|...|...|
### **sensor**(dict)
| key | value | description |
| :--- | :--- | :---|
| 'locational' |  bool  | whether sensor has locational information or not |
|'directional'| bool | whether sensor has directional information or not |
|'sensor'| [sensor_{sensor_name}(pandas.DataFrame)](https://github.com/i-SAS/i-SAS_documentation/wiki/Data-on-Python/_edit#sensordict) | information of each sensor point |

### **sensor_{sensor_name}**(pandas.DataFrame)
_example(direction_x-z is optional)_
| data_id| x | y | z | direction_x | direction_y | direction_z |
| :--- | :--- | :--- | :--- | :--- | :--- | :--- |
| 1 | 0 | 0 | 0 | 1 | 0 | 0 |
| 2 | 1 | 0 | 0 | 1 | 1 | 0 |
| 3 | 2 | 0 | 0 | 1 | 0 | 0 |

### **instances**(dict)
| key | value | description |
| :--- | :--- | :---|
|  instance_name (str) |  [instance(dict)](https://github.com/i-SAS/i-SAS_documentation/wiki/Data-on-Python/_edit#instancedict)  |  information about instances|
|...|...|...|

### **instance**(dict)
| key | value | description |
| :--- | :--- | :---|
| 'package_name' | str | package name |
| 'part_name' | str | part name |
| 'data_connections' | [instance_data_connections(list)](https://github.com/i-SAS/i-SAS_documentation/wiki/Data-on-Python/_edit#instance_data_connectionslist) | list of connection of instance name and data name |
### **instance_data_connections**(list)
| index | value | description |
| :--- | :--- | :---|
| 0 | [instance data connection(dict)](https://github.com/i-SAS/i-SAS_documentation/wiki/Data-on-Python/_edit#instance-data-connectiondict) | connection of instance name and data name |
|...|...|...|

### **instance data connection**(dict)
| key | value | description |
| :--- | :--- | :---|
| 'data_name' | str | data name |
| 'part_name' | str | part name |

### **time_series**(pandas.DataFrame)
_example(columns is data_id)_
| time(UNIX time) | 1 | 2 | 3 | 4 | 5 | ...
| :--- | :--- |:--- | :--- |:--- |:--- | ---
| . | 1 | 1 | 1 | 1 | 1 | ...
| . | 2 | 0 | 0 | 0 | 0 | ...
| . | 0 | 0 | 0 | 0 | 0 | ...

### **structural_models**(dict)
| key | value | description |
| :--- | :--- | :---|
|  structural model name (str) |  [structural model (dict)](https://github.com/i-SAS/i-SAS_documentation/wiki/Data-on-Python/_edit#structural-modeldict)  |  information about structural models |
|...|...|...|



### **structural model**(dict)
| key | value | description |
| :--- | :--- | :---|
| 'fe_node' | [fe_node(pandas.DataFrame)](https://github.com/i-SAS/i-SAS_documentation/wiki/Data-on-Python/_edit#fe_nodepandasdataframe) | node information of structural model |
| 'fe_elem' | [fe_elem(pandas.DataFrame)](https://github.com/i-SAS/i-SAS_documentation/wiki/Data-on-Python/_edit#fe_elempandasdataframe) | element information of structural model |
| 'fe_connection' | [fe_connection(pandas.DataFrame)](https://github.com/i-SAS/i-SAS_documentation/wiki/Data-on-Python/_edit#fe_connectionpandasdataframe) | node connection information of structural model |
| 'fe_constraint' | [fe_constraint(pandas.DataFrame)](https://github.com/i-SAS/i-SAS_documentation/wiki/Data-on-Python/_edit#fe_constraintpandasdataframe) | constraint information of structural model |
| 'fe_point_load' | [fe_point_load(pandas.DataFrame)](https://github.com/i-SAS/i-SAS_documentation/wiki/Data-on-Python/_edit#fe_point_loadpandasdataframe) | point load information of structural model |

### **fe_node**(pandas.DataFrame)
fe_node_id | x | y | z | ...
-- | -- | -- | -- | --
1 | 0 | 0 | 0 | ...
2 | 1 | 0 | 0 | ...
3 | 0 | 1 | 0 | ...
4 | 1 | 1 | 0 | ...
### **fe_elem**(pandas.DataFrame)
fe_elem_id | elem_type | node_num | r3 | youngs_modulus | poissons_ratio | density | yield_stress | ...
-- | -- | -- | -- | -- | -- | -- | -- | -- |
1 | iQS4 | 4 | 0 | 206000 | 0.3 | 7.85e-9 | 315 |...

### **fe_connection**(pandas.DataFrame)
fe_connection_id | fe_node_id | fe_elem_id | thickness
-- | -- | -- | --
1 | 1 | 1 | 0.1
2 | 2 | 1 | 0.1
3 | 3 | 1 | 0.1
4 | 4 | 1 | 0.1

### **fe_constraint**(pandas.DataFrame)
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

### **fe_point_load**(pandas.DataFrame)

fe_point_load_id | fe_node_id | coord_sys | load_type | x | y | z | load
-- | -- | -- | -- | -- | -- | --  | --
1 | 3 | global | force | 2 | 1 | 0 | 100
2 | 4 | global | moment | 0 | 0 | 1 | 100