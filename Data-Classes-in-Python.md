# Overview

Static data and dynamic data are managed data classes in Python.
They are inputs and outputs of i-SAS Subpackages.

# Static data

Static data is data that is set at once before running the call process.

There are four static data in i-SAS.
1. **time_series_metadata**: Metadata according to time series data.
2. **instance_metadata**: Metadata according to model instances.
3. **sensors**: Entities and metadata about sensors. 
4. **structural_models**: Entities and metadata about structural models. 

## 1. time_series_metadata

### time_series_metadata (dict)

key | value type | description
:-- | :-- | :--
data name (str) | dict | Metadata of the time series data.
... | ... | ...

### time_series_metadata[data_name] (dict)

key | value type | description
:-- | :-- | :--
'metadata' | dict | Metadata of the time series data.
'connections' | dict (optional) | Connection data between the time series data and structural models.

### time_series_metadata[data_name]['metadata'] (dict)

key | value type | description
:-- | :-- | :--
'sensor_name' | str (optional) | A name of the sensor by which the time series data was measured.
'coord_sys' | str | A name of the coordinate system in which the time series data was defined.
'structural_model_names' | List[str] (optional) | A list of the names of the structural models in which the time series data was calculated. 
'model_component_types' | List[str] (optional) | A list of the component types of the structural model according to the time series data. The order is according to 'structural_model_names'.
'r1s' | List[float] (optional) | A list of the r1 parameter of the structural model according to the time series data. The order is according to 'structural_model_names'.
'r2s' | List[float] (optional) | A list of the r2 parameter of the structural model according to the time series data. The order is according to 'structural_model_names'.
'r3s' | List[float] (optional) | A list of the r3 parameter of the structural model according to the time series data. The order is according to 'structural_model_names'.

### time_series_metadata[data_name]['connections'] (dict)

key | value type | description
:-- | :-- | :--
structural model name (str) | pandas.DataFrame | Connection data between the time series data and the structural model.
... | ... | ...

### time_series_metadata[data_name]['connections'][structural_model_name] (pandas.DataFrame)

Example.

data id | fe_elem_id | r1 | r2 | r3
:-- | :-- | :-- | :-- | :--
1 | 1641 | 0.0 | 0.0 | -1.0 
2 | 1721 | 0.0 | 0.0 | -1.0
3 | 1801 | 0.0 | 0.0 | 1.0
4 | 1881 | 0.0 | 0.0 | 1.0
... | ... | ... | ... | ...


## 2. instance_metadata

### instance_metadata (dict)

key | value type | description
:-- | :-- | :--
instance name (str) | dict | Metadata according to the model instance.
... | ... | ...

### instance_metadata[instance_name] (dict)

key | value type | description
:-- | :-- | :--
'model_name' | str | A name of the model from which the instance was constructed.
'input_data_names' | List[str] | A list of time series data names which is one of the inputs to the instance.
'output_data_names' | List[str] | A list of time series data names which is one of the outputs from the instance.

## 3. sensors

### sensors (dict)

key | value type | description
:-- | :-- | :--
sensor name (str) | dict | Entities, and metadata of the sensor.
... | ... | ... |

### sensors[sensor_name] (dict)

key | value type | description
:-- | :-- | :--
'metadata' | dict | Metadata of the sensor.
'sensor' | pandas.DataFrame | An entity of the sensor.
'connections' | dict (optional) | Connection data between the sensor and structural models.

### sensors[sensor_name]['metadata'] (dict)

key | value type | description
:-- | :-- | :--
'locational' | bool | A flag if the sensor is locational.
'directional' | bool | A flag if the sensor is directional.
'structural_model_names' | List[str] (optional) | A list of the names of the structural models in which the sensor data was related. 
'model_component_types' | List[str] (optional) | A list of the component types of the structural model according to sensor data. The order is according to 'structural_model_names'.
'r1s' | List[float] (optional) | A list of the r1 parameter of the structural model according to the sensor data. The order is according to 'structural_model_names'.
'r2s' | List[float] (optional) | A list of the r2 parameter of the structural model according to the sensor data. The order is according to 'structural_model_names'.
'r3s' | List[float] (optional) | A list of the r3 parameter of the structural model according to the sensor data. The order is according to 'structural_model_names'.

### sensors[sensor_name]['sensor'] (pandas.DataFrame)

Example (direction_x-z is optional).

sensor_id | x | y | z | direction_x | direction_y | direction_z
:-- | :-- | :-- | :-- | :-- | :-- | :--
1 | 0 | 0 | 0 | 1 | 0 | 0
2 | 1 | 0 | 0 | 1 | 1 | 0
3 | 2 | 0 | 0 | 1 | 0 | 0
... | ... | ... | ... | ... | ... | ...

### sensors[sensor_name]['connections'] (dict)

key | value type | description
:-- | :-- | :--
structural model name (str) | pandas.DataFrame | Connection data between the sensor and the structural model.
... | ... | ...

### sensors[sensor_name]['connections'][structural_model_name] (pandas.DataFrame)

Example.

sensor_id | fe_elem_id | r1 | r2 | r3
:-- | :-- | :-- | :-- | :--
1 | 1641 | 0.0 | 0.0 | -1.0
2 | 1721 | 0.0 | 0.0 | -1.0
3 | 1801 | 0.0 | 0.0 | 1.0
4 | 1881 | 0.0 | 0.0 | 1.0
... | ... | ... | ... | ...

## 4. structural_models

### structural_models (dict)

key | value type | description
:-- | :-- | :--
structural model name (str) | dict | Entities, and metadata of the structural model.
... | ... | ...

### structural_models[structural_model_name] (dict)

key | value type | description
:-- | :-- | :--
'metadata' | dict | Metadata of the structural model.
'fe_node' | pandas.DataFrame (optional) | Node data of the finite element model.
'fe_elem' | pandas.DataFrame (optional) | Element data of the finite element model.
'fe_connection' | pandas.DataFrame (optional) | Connection data between nodes and elements of the finite element model.
'fe_constraint' | pandas.DataFrame (optional) | Constraint data of the finite element model.

### structural_models[structural_model_name]['metadata'] (dict)

key | value type | description
:-- | :-- | :--
'model_type' | str | A type of structural model.


### structural_models[structural_model_name]['fe_node'] (pandas.DataFrame)

Example.

fe_node_id | x | y | z | ...
:-- | :-- | :-- | :-- | --
1 | 0 | 0 | 0 | ...
2 | 1 | 0 | 0 | ...
3 | 0 | 1 | 0 | ...
4 | 1 | 1 | 0 | ...
... | ... | ... | ... | ...


### structural_models[structural_model_name]['fe_elem'] (pandas.DataFrame)

Example.

fe_elem_id | elem_type | node_num | r3 | youngs_modulus | poissons_ratio | density | yield_stress | ...
:-- | :-- | :-- | :-- | :-- | :-- | :-- | :-- | --
1 | iQS4 | 4 | 0 | 206000 | 0.3 | 7.85e-9 | 315 | ...
... | ... | ... | ... | ... | ... | ... | ... | ...

### structural_models[structural_model_name]['fe_connection'] (pandas.DataFrame)

Example.

fe_connection_id | fe_node_id | fe_elem_id | thickness
:-- | :-- | :-- | :--
1 | 1 | 1 | 0.1
2 | 2 | 1 | 0.1
3 | 3 | 1 | 0.1
4 | 4 | 1 | 0.1
... | ... | ... | ...


### structural_models[structural_model_name]['fe_constraint'] (pandas.DataFrame)

Example.

fe_constraint_id | fe_node_id | coord_sys | component | constraint
:-- | :-- | :-- | :-- | :--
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
... | ... | ... | ... | ...

# Dynamic data (time series data)

Dynamic data is data that is updated in the call process.

## time_series

### data (dict)

key | value type | description
:-- | :-- | :--
data_name　(str) | pandas.DataFrame | Time series data.

### data[data_name] (pandas.DataFrame)

Example (columns is data_id).

time(UNIX time) | 1 | 2 | 3 | 4 | 5 | ...
:-- | :-- |:-- | :-- |:-- |:-- | --
. | 1 | 1 | 1 | 1 | 1 | ...
. | 2 | 0 | 0 | 0 | 0 | ...
. | 0 | 0 | 0 | 0 | 0 | ...
... | ... | ... | ... | ... | ... | ...
