### **sensing_output_metadata**

pandas.DafaFrame (index: 'data_name', columns = {'instance_name',&nbsp; 'sensor_name',&nbsp; 'coord_sys'})

### **sensors**
dict {'sensor_name (str, list[str])': dict \
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;{'locational':&nbsp;bool,\
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;'directional':&nbsp;bool,\
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;'sensors':&nbsp;sensor_{sensor_name}(pandas.DataFrame),\
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;'structural_model_connections':&nbsp;list\
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;}

### **sensor_structural_model_connection**
list[dict{'sensor_name': str, 'structural_model': str}]

### **sensor_{sensor_name}**
pandas.DataFrame(index: 'data_id', columns= {'x', 'y', 'z', 'direction_x', 'direction_y','direction_z'}) *direction is optional

### **instances**
dict {instance_name (str): dict{'package_name': str,'part_name': str,'data_connections': instance_data_connections(list[dict])}

### **instance_data_connections**
list[{'data_name': str, 'part_name': str}]

### **analysis_output_metadata**
pandas.DafaFrame (index: 'data_name', columns = {'instance_name', &nbsp;'structural_model_name', &nbsp;'coord_sys'})

### **structural_models**
dict{'structure name(str)':dict{\
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;'model_type': str,\
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;'fe_node':pandas.DataFrame,\
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;'fe_elem': pandas.DataFrame,\
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;'fe_connection': pandas.DataFrame,\
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;'fe_constraint': pandas.DataFrame,\
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;'fe_point_load': pandas.DataFrame}}

### **sensor_structural_model_connection_{sensor_name}_{structural_model_name}**
dict{'sensor_name(str)': pandas.DataFrame(index: 'data_id(int)' columns= {'fe_elem_id(int)', 'r1(float)', 'r2(float)', 'r3(float)'})}

### **analysis_structural_model_connection_{sensor_name}_{structural_model_name}**
dict{'structural model name (str, list[str])': pandas.DataFrame(index: 'data_id(int)', columns = {'fe_elem_id(int)', 'r1(float)', 'r2(float)','r3(float)'})}


### **analysis_output_metadata**
pandas.DataFrame(index: 'data_name(str)', columns = {'instance_name(str)', 'structural_model_name(str)', 'coord_sys(str)'}


### **time_series**
pandas.DataFrame(index: 'time(int)', columns = {data_id (int)})

