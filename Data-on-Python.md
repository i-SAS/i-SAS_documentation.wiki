### **sensing_output_metadata**

pandas.DafaFrame (index: 'data_name', columns = {'instance_name',&nbsp; 'sensor_name',&nbsp; 'coord_sys'})

### **sensors**
dict {'sensor_name (str, list[str])': dict \
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;{'locational':&nbsp;bool,\
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;'directional':&nbsp;bool,\
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;'sensors':&nbsp;pandas.DataFrame,\
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;'structural_model_connections':&nbsp;list\
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;}
* sensors pandas.DataFrame(index: 'data_id', columns= {'x', 'y', 'z', 'direction_x', 'direction_y','direction_z'}) *direction is optional

### **sensor_structural_model_connection**
dict{'sensor_name(str)': pandas.DataFrame(index: 'data_id(int)' columns= {'fe_elem_id(int)', 'r1(float)', 'r2(float)', 'r3(float)'})}

### **sensor_{sensor_name}**

### **instances**
dict {instance_name (str): dict{'package_name': str,'part_name': str,'data_connections': list[dict]}
* data_connection
list[{'data_name': str, 'part_name': str}]

### **instance_data_connections**


### **analysis_output_metadata**
pandas.DafaFrame (index: 'data_name', columns = {'instance_name', &nbsp;'structural_model_name', &nbsp;'coord_sys'})

### **structural_model**
dict{'structure name(str)':dict{\
'model_type': str,\
'fe_node':pandas.DataFrame,\
'fe_elem': pandas.DataFrame,\
'fe_connection': pandas.DataFrame,\
'fe_constraint': pandas.DataFrame,\
'fe_point_load': pandas.DataFrame}}

### **sensor_structural_model_connection_{sensor_name}_{structural_model_name}**

### **analysis_structural_model_connection**
dict{'structural model name (str, list[str])': pandas.DataFrame(index: 'data_id(int)', columns = {'fe_elem_id(int)', 'r1(float)', 'r2(float)','r3(float)'})}


### **sensing_output_metadata**
pandas.DataFrame(index: 'data_name(str)', columns= {'instance name(str)', 'sensor_name(str)', 'coord_sys(str)'})

### **analysis_output_metadata**
pandas.DataFrame(index: 'data_name(str)', columns = {'instance_name(str)', 'structural_model_name(str)', 'coord_sys(str)'}


