# Overview

Static data and dynamic data are managed data classes in Python.
They are inputs and outputs of i-SAS Subpackages.

These data classes are reversible to i-SAS Data.

# Static data

Static data is data that is set at once before running the call process.

Data　class has attributes including other dataclass as below.

- StaticData
  - ServiceMetadata
  - TimeSeriesMetadata
    - StructuralModelInfo
    - SensorInfo
  - InstanceMetadata
    - InstanceInputMetadata
    - InstanceOutputMetadata
  - Sensor
    - StructuralModelInfo
  - StructuralModel

The overview of each data　class is followings.

1. **StaticData**: Top dataclass for static data, whose attributes including all dataclass of static data.
2. **ServiceMetadata**: Metadata according to service (container).
3. **TimeSeriesMetadata**: Metadata according to time series data.
4. **InstanceMetadata**: Metadata according to model instances.
5. **Sensor**: Entities and metadata about sensors. 
6. **StructuralModel**: Entities and metadata about structural models. 
7. **StructuralModelInfo**: Metadata of the relationship to the strcutrual model.
8. **SensorInfo**: Metadata of the relationship to the sensor.
9. **InstanceInputMetadata**: Metadata of inputs to the instance.
10. **InstanceOutputMetadata**: Metadata of outputs to the instance.

## 1. StaticData
Top dataclass for static data, whose attributes including all dataclass of static data.

### Attributes

Attributes | Type | Description
--- | --- | --- 
service_metadata | dict[str, ServiceMetadata] | Metadata according to service. The key is service name.
time_series_metadata | dict[str, TimeSeriesMetadata] | Metadata according to time series data. The key is data name.
instance_metadata | dict[str, InstanceMetadata] | Metadata according to model instances. The key is instance name.
sensors | dict[str, Sensor] | Entities and metadata about sensors. The key is sensor name.
structural_models | dict[str, StructuralModel] | Entities and metadata about structural models. The key is structural model name.


## 2. ServiceMetadata
Metadata according to service (container).

### Attributes

Attributes | Type | Description
--- | --- | --- 


## 3. TimeSeriesMetadata
Metadata according to time series data.

### Attributes

Attributes | Type | Description
--- | --- | --- 
coord_sys | str \| None | A name of the coordinate system in which the time series data was defined.
sensor_info | dict[str, SensorInfo] | Metadata of the relationship to the sensor. The key is sensor name.
structural_model_info | dict[str, StructuralModelInfo] | Metadata of the relationship to the strcutrual model. The key is structural model name.


## 4. InstanceMetadata
Metadata according to model instances.

### Attributes

Attributes | Type | Description
--- | --- | ---
model_name | str | A name of the model from which the instance was constructed.
service_name | str | A name of the service in which the instance was constructed.
input_metadata | dict[str, InstanceInputMetadata] | Metadata of inputs to the instance. The key is input data name.
output_metadata | dict[str, InstanceOutputMetadata] | Metadata of outputs to the instance. The key is output data name.


## 5. Sensor
Entities and metadata about sensors. 

### Attributes

Attributes | Type | Description
--- | --- | ---
locational | bool | A flag if the sensor is locational.
directional | bool | A flag if the sensor is directional.
structural_model_info | dict[str, StructuralModelInfo] | Metadata of the relationship to the strcutrual model. The key is structural model name.
data | pd.DataFrame \| None | An entity of the sensor.


Example of data.

sensor_id | x | y | z | direction_x | direction_y | direction_z
:-- | :-- | :-- | :-- | :-- | :-- | :--
1 | 0 | 0 | 0 | 1 | 0 | 0
2 | 1 | 0 | 0 | 1 | 1 | 0
3 | 2 | 0 | 0 | 1 | 0 | 0
... | ... | ... | ... | ... | ... | ...

- sensor_id: The ID of the sensor point.
- x, y, z (optional): The location of the sensor.
- direction_x, direction_y, direction_z: The direction of the sensor.


## 6. StructuralModel
Entities and metadata about structural models. 

### Attributes of PointCloud

Attributes | Type | Description
--- | --- | ---
point_cloud | pd.DataFrame \| None | Point data of the point cloud model.

### Attributes of FiniteElementModel

Attributes | Type | Description
--- | --- | ---
fe_node | pd.DataFrame \| None | Node data of the finite element model.
fe_elem | pd.DataFrame \| None | Element data of the finite element model.
fe_connection | pd.DataFrame \| None | Connection data between nodes and elements of the finite element model.
fe_constraint | pd.DataFrame \| None | Constraint data of the finite element model.


Example of fe_node.

fe_node_id | x | y | z | ...
:-- | :-- | :-- | :-- | --
1 | 0 | 0 | 0 | ...
2 | 1 | 0 | 0 | ...
3 | 0 | 1 | 0 | ...
4 | 1 | 1 | 0 | ...
... | ... | ... | ... | ...


Example of fe_element.

fe_elem_id | elem_type | node_num | r3 | youngs_modulus | poissons_ratio | density | yield_stress | ...
:-- | :-- | :-- | :-- | :-- | :-- | :-- | :-- | --
1 | iQS4 | 4 | 0 | 206000 | 0.3 | 7.85e-9 | 315 | ...
... | ... | ... | ... | ... | ... | ... | ... | ...

### structural_models[structural_model_name]['fe_connection'] (pandas.DataFrame)


Example of fe_connection.

fe_connection_id | fe_node_id | fe_elem_id | thickness
:-- | :-- | :-- | :--
1 | 1 | 1 | 0.1
2 | 2 | 1 | 0.1
3 | 3 | 1 | 0.1
4 | 4 | 1 | 0.1
... | ... | ... | ...


Example of fe_constraint.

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


### Attributes of GraphModel

Attributes | Type | Description
--- | --- | ---
graph_node | pd.DataFrame \| None | Node data of the graph model.
graph_edge | pd.DataFrame \| None | Edge data of the graph model.


## 7. StructuralModelInfo
Metadata of the relationship to the strcutrual model.

### Attributes

Attributes | Type | Description
--- | --- | ---
id | int \| None | The ID of the relationship.
component_name | str \| None | The component types of the structural model according to the time series data. 
connection | pd.DataFrame \| None | Connection data between the data and structural models.

Example of connection.

data id | fe_elem_id | r1 | r2 | r3
:-- | :-- | :-- | :-- | :--
1 | 1641 | 0.0 | 0.0 | -1.0 
2 | 1721 | 0.0 | 0.0 | -1.0
3 | 1801 | 0.0 | 0.0 | 1.0
4 | 1881 | 0.0 | 0.0 | 1.0
... | ... | ... | ... | ...

- data id: The ID of the data point.
- fe_elem_id: The ID of the strucrural model point acoording to the data point.
- r1 (optional): r1 parameter of the structural model according to the time series data.
- r2 (optional): r2 parameter of the structural model according to the time series data.
- r3 (optional): r3 parameter of the structural model according to the time series data.


## 8. SensorInfo
Metadata of the relationship to the sensor.

### Attributes

Attributes | Type | Description
--- | --- | ---
id | int \| None |  The ID of the relationship.


## 9. InstanceInputMetadata
Metadata of inputs to the instance.

### Attributes

Attributes | Type | Description
--- | --- | ---
id | int \| None |  The ID of the relationship.


## 10. **InstanceOutputMetadata
Metadata of outputs to the instance.

### Attributes

Attributes | Type | Description
--- | --- | ---
id | int \| None |  The ID of the relationship.


# Dynamic data

Dynamic data is data that is updated in the call process.

Data　class has attributes including other dataclass as below.

- DynamicData
  - TimeSeriesData
  - TimeSeriesBatchMetadata
    - TimeSeriesBatchDependencies

The overview of each data　class is followings.

1. **DynamicData**: Top dataclass for dynamic data, whose attributes including all dataclass of dynamic data.
2. **TimeSeriesData**: Entities about time-series data.
3. **TimeSeriesBatchMetadata**: Metadata of the batch of the time-series data.
4. **TimeSeriesBatchDependencies**: Metadata of the dependencies of the time-series batch.

## 1. DynamicData
Top dataclass for dynamic data, whose attributes including all dataclass of dynamic data.

### Attributes

Attributes | Type | Description
--- | --- | ---
time_series_data | dict[str, TimeSeriesData] | Entities about time-series data. The key is data name.
time_series_batch_metadata | dict[str, TimeSeriesBatchMetadata] | Metadata of the batch of time-series data. The key is batch ID.

## 2. TimeSeriesData
Entities about time-series data.

### Attributes

Attributes | Type | Description
--- | --- | ---
fields | pd.DataFrame | Entities about time-series data.
tags | pd.DataFrame | Tags according to the time-series record. `batch_id`, `service_name` and `batch_datetime`.


Example of fields.

time(datetime) | batch_id | service_name | batch_datetime | 1 | 2 | 3 | 4 | 5 | ...
:-- | --- | --- | --- | :-- |:-- | :-- |:-- |:-- | --
YYYY-MM-DD hh:mm:ss[.ffffff] | mesurement_xx | measurement | xx | 1 | 1 | 1 | 1 | 1 | ...
YYYY-MM-DD hh:mm:ss[.ffffff] | mesurement_xx | measurement | xx |  2 | 0 | 0 | 0 | 0 | ...
YYYY-MM-DD hh:mm:ss[.ffffff] | mesurement_xx | measurement | xx |  0 | 0 | 0 | 0 | 0 | ...
... | ... | ... | ... | ... | ... | ... | ... | ... | ...

- batch_id: The ID of the batch.
- service_name: A name of the service.
- batch_datetime: A datetime of the batch started.
- The otehr columns is data_id.
- The index is datetime.


## 3. TimeSeriesBatchMetadata
Metadata of the batch of the time-series data.

### Attributes

Attributes | Type | Description
--- | --- | ---
service_name | str | A name of the service in whitch the batch calculated.
batch_datetime | datetime | A datetime of the batch started.
dependencies | dict[int, TimeSeriesBatchDependencies] | Metadata of the dependencies of the time-series batch. The key is ID of the dependent batch.


## 4. TimeSeriesBatchDependencies
Metadata of the dependencies of the time-series batch.

### Attributes

Attributes | Type | Description
--- | --- | ---
id | int \| None |  The ID of the relationship.
