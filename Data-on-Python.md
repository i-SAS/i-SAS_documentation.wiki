### **sensing_output_metadata**

pandas.DafaFrame (index: 'data_name', columns = {'instance_name',&nbsp; 'sensor_name',&nbsp; 'coord_sys'})

### **analysis_output_metadata**
pandas.DafaFrame (index: 'data_name', columns = {'instance_name', &nbsp;'structural_model_name', &nbsp;'coord_sys'})

### **instances**

### **sensor**
dict {'sensor_name (str)': dict \
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;{'locational':&nbsp;bool,\
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;'directional':&nbsp;bool,\
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;'sensors':&nbsp;pandas.DataFrame,\
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;'structural_model_connections':&nbsp;list\
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;}
* sensors pandas.DataFrame(index: 'data_id', columns= {'x', 'y', 'z', 'direction_x', 'direction_y','direction_z'}) *direction is optional

### **structural_model**
dict{'structure name(str)':dict\
}