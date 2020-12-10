### **output_metadata**(pandas.DafaFrame)
_example_
| data_name| instance name | sensor name | structural model name | coord sys |
| :--- | :--- | :--- | :--- | :--- |
| rosette_strain_x | sensor_simulator | rosette | beam | local |
| rosette_strain_y | sensor_simulator | rosette | beam | local |
| rosette_strain_xy | sensor_simulator | rosette | beam | local |


### **sensors**(dict)
dict {'sensor_name (str, list[str])': dict
         {'locational': bool,
         'directional': bool,
         'sensor': sensor_{sensor_name}(pandas.DataFrame),
         }
| key | value | description |
| :--- | :--- | :---|
|  sensor_name (str, list[str]) |  sensors(dict)  |  information about sensors |

### **sensor_{sensor_name}**(pandas.DataFrame)
_example(direction_x-z is optional)_
| data_id| x | y | z | direction_x | direction_y | direction_z |
| :--- | :--- | :--- | :--- | :--- | :--- | :--- |
| 0 | 0 | 0 | 0 | 1 | 0 | 0 |
| 1 | 1 | 0 | 0 | 1 | 1 | 0 |
| 2 | 2 | 0 | 0 | 1 | 0 | 0 |
index: 'data_id', columns= {'x', 'y', 'z', 'direction_x', 'direction_y','direction_z'}) *direction is optional

### **instances**(dict)
dict {instance_name (str): dict{'package_name': str,'part_name': str,'data_connections': instance_data_connections(list[dict])}
| key | value | description |
| :--- | :--- | :---|
|  instance_name (str) |  instances(dict)  |  information about instances


### **instance_data_connections**(list)
list[{'data_name': str, 'part_name': str}]
| index | value | description |
| :--- | :--- | :---|
| 0 | dict type data | connection of instance name and data name |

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
|  structural model name (str) |  dict type data  |  information about structural models |

### **time_series**(pandas.DataFrame)
_example(columns is data_id(int))_
| time(UNIX time) | 1 | 2 | 3 | 4 | 5 |
| :--- | :--- |:--- | :--- |:--- |:--- |
| . | 1 | 1 | 1 | 1 | 1 |
| . | 2 | 0 | 0 | 0 | 0 |
| . | 0 | 0 | 0 | 0 | 0 |
