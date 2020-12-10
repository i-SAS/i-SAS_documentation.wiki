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
|  sensor_name (str, list[str]) |  sensor(dict) |  information about sensors |

### **sensor_data**(dict)
| key | value | description |
| :--- | :--- | :---|
| 'locational' |  bool  | whether sensor has locational information or not |
|'directional'| bool | whether sensor has directional information or not |
|'sensor'| sensor_{sensor_name}(pandas.DataFrame) | phisical data of sensor |

### **sensor_{sensor_name}**(pandas.DataFrame)
_example(direction_x-z is optional)_
| data_id| x | y | z | direction_x | direction_y | direction_z |
| :--- | :--- | :--- | :--- | :--- | :--- | :--- |
| 0 | 0 | 0 | 0 | 1 | 0 | 0 |
| 1 | 1 | 0 | 0 | 1 | 1 | 0 |
| 2 | 2 | 0 | 0 | 1 | 0 | 0 |

### **instances**(dict)
| key | value | description |
| :--- | :--- | :---|
|  instance_name (str) |  instance(dict)  |  information about instances

### **instance**(dict)
| key | value | description |
| :--- | :--- | :---|
| 'package_name' | str | package name |
| 'part_name' | str | part name |
| 'data_connections' | instance_data_connections(list) | list of connection of instance name and data name |
### **instance_data_connections**(list)
| index | value | description |
| :--- | :--- | :---|
| 0 | instance data connection | connection of instance name and data name |

### **instance data connection**(dict)
| key | value | description |
| :--- | :--- | :---|
| 'data_name' | str | data name |
| 'part_name' | str | part name |

### **structural_models**(dict)
dict{'structure name(str)':dict{\
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;'model_type': str,\
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;'fe_node':pandas.DataFrame,\
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;'fe_elem': pandas.DataFrame,\
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;'fe_connection': pandas.DataFrame,\
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;'fe_constraint': pandas.DataFrame,\
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;'fe_point_load': pandas.DataFrame}}
| key | value | description |
| :--- | :--- | :---|
|  structural model name (str) |  structural model (dict)  |  information about structural models |

### **time_series**(pandas.DataFrame)
_example(columns is data_id(int))_
| time(UNIX time) | 1 | 2 | 3 | 4 | 5 |
| :--- | :--- |:--- | :--- |:--- |:--- |
| . | 1 | 1 | 1 | 1 | 1 |
| . | 2 | 0 | 0 | 0 | 0 |
| . | 0 | 0 | 0 | 0 | 0 |




### **instance data connection**(dict)

### **structural model**(dict)

### **fe_node**(pandas.DataFrame)

### **fe_elem**(pandas.DataFrame)

### **fe_connection**(pandas.DataFrame)

### **fe_constraint**(pandas.DataFrame)

### **fe_point_load**(pandas.DataFrame)
