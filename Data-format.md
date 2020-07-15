**TODO: translate this into English**

# 概要
## データの範囲
ここでは、i-SASのプロジェクトレポジトリ、またはi-SASのデータベース上に保持され、プロジェクト実行時にi-SASプログラムによって読み書きされる情報をデータとする。

データに含まれる情報の例
- センサの測定値
- 有限要素モデル
- 時系列データ
- パッケージの設定ファイル

データに含まれない情報の例
- ソースコード
- mysqlの設定ファイル
- git管理に関するファイル
- pythonパッケージ管理に関するファイル
- ドキュメント化に関するファイル
- データベースやファイルに出力されない関数の出力

## データの形態
データの管理形態は次の3つに分類される

- **text file**
ユーザーによって用意された設定ファイル、外部プログラムによって生成されたデータ
- **database**
i-SASによって生成・使用するデータ
- **binary file (pickle)**
インスタンスを保存する場合などを除いて、基本的に使用しない。

## データベースの運用
### データベースの種類
DT-projectにおいては、3つのデータベースを使い分ける。

#### 1. テンポラルデータベース
SAコンテナ一つに対して、一つ用意する。
SSで出力したデータをSAで処理するまでのバッファーとして機能する。
SAはイテレーションごとに、蓄積したデータを平均処理などし全消去する。

#### 2. オンボードデータベース
SSとSAから出力したデータを全て保持する。

#### 3. オンラインデータベース
複数のシステムの長期的なデータを保持する。
システム間のデータの共有や、過去のデータの分析・予測を行うために用いる。
2から3への移行は、基本的に陸上の有線環境において行う。

### モジュールごとの入出力
module | input | output
-- | -- | --
SS | - | 1 and 2
SA | 1 | 2
DA | 2 or 3 | 2 or 3
GUI | 2 or 3 | -

### 運用上の注意点
- サンプリングレートによって適切な時間でテーブルを切り替える
- 繰り返し参照されるデータにはインデックスをつける
- クエリはよく吟味して作成する
- データベース名、テーブル名、カラム名はすべて小文字で統一(使用可能文字: a-z, 0-9, _)

**参考**
[SQLアンチパターン斜め読み](https://qiita.com/mizunokura/items/90c11a209b4cdeb56a49)

## プロジェクトdocker環境のファイル構成
```project
root/
├ datadrive/  # drive管理
│ ├ data/
│ │ ├sensing_system/
│ │ │ ├ output.csv
│ │ │ └ output_time.csv
│ │ ├ sensor/
│ │ │ ├ list.csv
│ │ │ ├ {sensor_name}.csv
│ │ │ └ ...
│ │ ├ sensor_structural_model_connection
│ │ │ ├ {sensor_name}_{structural_model_name}.csv
│ │ │ └ ...
│ │ ├ structural_analysis/
│ │ │ ├ output.csv
│ │ │ └ output_time.csv
│ │ ├ structural_model/
│ │ │ ├ list.csv
│ │ │ ├ {structural_model_name}_{model_component_type}.csv
│ │ │ └ ...
│ │ └ time_series/
│ │   ├ sensing_system_{output_data_name}_{time_stamp}.csv
│ │   ├ structural_analysis_{output_data_name}_{time_stamp}.csv
│ │   └ ...
│ └ ...
└ {project_name}/  # github管理
  ├ cfg/
  │ ├ project.cfg
  │ ├ {package_name}.cfg
  │ └ ...
  └ ...
```
方針: 重いファイルはgitで管理しない

# データ
## データ分類
i-SASに関するデータは以下のいずれかの分類に属する。

- **config**
i-SASに関する設定ファイル群
- **sensing_system**
SensingSystemに関するデータ
    - `output`
    - `output_time`
- **sensor**
各センサ情報が記述されたファイル群
    - `{sensor_name}`
    ``` sensor_type
    nonlocational-nondirectional
    nonlocational-directional
    locational-nondirectional
    locational-directional
    ```
- **sensor_structural_model_connection**
各センサと構造モデルの関係を記述したデータ
    - `list`
    - `{sensor_name}_{structural_model_name}`
- **structural_analysis**
StructuralAnalysisに関するデータ
    - `output`
    - `output_time`
- **structural_model**
構造モデルに関するデータ
    - `list`
    - `{structural_model_name}_{model_component_type}`
    ``` model_type
    point_cloud
    fe
    graph
   ```
- **time_serise**
時系列に従って生成される全てのデータ
    - `sensing_system_{sensor_name}_{quantity_name}_{time_stamp}`
    - `structural_analysis_{structural_analysis_name}_{quantity_name}_{time_stamp}`

## データ詳細
### config
- 形態: text file
- 形式: yaml

#### project.cfg
project全体に関する設定を記述する。
- 位置: `/root/{project_name}/data/cfg/project.cfg`

**各プロジェクトのconfigの有無**

file | SA | DA | OP | DT
-- | -- | -- | -- | --
database | - | - | - | ✔
sensing_system | ✔ | ✔ | ✔ | ✔
structural_analysis | ✔ | - | ✔ | ✔
database_analysis | - | ✔ | ✔ | ✔
optimization | - | - | ✔ | ✔
gui | - | - | - | ✔

```yaml
version: 0.0.1

project_name: {project_name}

database:
    temporal_database:
        database_num: 2
        database: 
            {project_name}_temporal-db_{sa_name1}:
            {project_name}_temporal-db_{sa_name2}:
    onboard_databse:
        database: 
            {project_name}_onboard-db:
                table_switch_interval: 600
                upload_interval: 3600
    online_database:
        database: 
            {project_name}_online-db:

sensing_system:
    ss_container_num: 5
    sensor_containers:
        weather-report:
            type: nonlocational-nondirectional
            sampling_rate: 1/3600
            datavase_to_use:
                {project_name}_onboard-db
        marker:
            type: locational-nondirectional
            sampling_rate: 10
            datavase_to_use:
                {project_name}_temporal-db_{sa_name1}
                {project_name}_onboard-db
        rosette:
            type: locational-nondirectional
            sampling_rate: 10
            datavase_to_use:
                {project_name}_temporal-db_{sa_name1}
                {project_name}_onboard-db
        strain-gauges:
            type: locational-directional
            sampling_rate: 10
            datavase_to_use:
                {project_name}_temporal-db_{sa_name1}
                {project_name}_onboard-db
        ofdr:
            type: locational-directional
            sampling_rate: 10
            datavase_to_use:
                {project_name}_temporal-db_{sa_name2}
    output: sensing_system_output

structural_analysis:
    external_structural_model:
        plate_fe:
            type: fe
    sa_container_num: 2
    sa_containers:
        {sa_name1}:
            temporal_database_to_use: {project_name}_temporal-db_{sa_name1}
        {sa_name2}:
            temporal_database_to_use: {project_name}_temporal-db_{sa_name2}
    output: structural_analysis_output

database_analysis:

optimization:

gui:

# TBD
```
#### `{package_name}.cfg`
各Subpackageに関する設定を記述する。
- 位置: `/root/{project_name}/data/cfg/{package_name}.cfg`
``` yaml
version: 0.0.1

package_name: {package_name}

# Subpackageによって異なる
```

### sensing_system

#### sensing_system_output
形態 | 形式 | 位置
-- | -- | --
textfile | csv | `/root/datadrive/data/sensing_system/output.csv`
database | table | `sensing_system_output`

**Example**

ouput_data_name | sensor_name | coords_sys 
-- | -- | --
marker_displacement_x | marker | global
marker_displacement_y | marker | global
marker_displacement_z | marker | global
rosette_strain_x | rosette | local
rosette_strain_y | rosette | local
rosette_strain_xy | rosette | local
ofdr_strain | ofdr | sensor

#### sensing_system_output_time
形態 | 形式 | 位置
-- | -- | --
textfile | csv | `/root/datadrive/data/sensing_system/output_time.csv`
database | table | `sensing_system_output_time`

*Example*

table_no | marker_displacement_x | marker_displacement_y | marker_displacement_z | rosette_strain_x  | rosette_strain_y | rosette_strain_xy | ofdr_strain
-- | -- | -- | -- | -- | -- | -- | -- 
 1 | yyyyMMdd_HHmmss | yyyyMMdd_HHmmss |  yyyyMMdd_HHmmss |  yyyyMMdd_HHmmss |  yyyyMMdd_HHmmss |  yyyyMMdd_HHmmss |  yyyyMMdd_HHmmss

### sensor
#### list
形態 | 形式 | 位置
-- | -- | --
textfile | csv | `/root/datadrive/data/sensor/list.csv`
database | table | `sensor_list`

*Example*

sensor_name | sensor_type
-- | --
strain_gauges | locational-directional

#### sensor
形態 | 形式 | 位置
-- | -- | --
textfile | csv | `/root/datadrive/data/sensor/{sensor_name}.csv`
database | table | `sensor_{sensor_name}`

---

**nonlocational-nondirectional**
sensor_infoファイルを持たない

---

**nonlocational-directional**
*Example*

sensor_id | direction_x | direction_y | direction_z
-- | -- | -- | --
1 | 1 | 0 | 0
2 | 0 | 1 | 0
3 | 0 | 0 | 1 

---

**locational-nondirectional**
*Example*

sensor_id | x | y | z
-- | -- | -- | --
1 | 0 | 0 | 0
2 | 1 | 1 | 0

---

**locational-directional**
*Example*

sensor_id | x | y | z | direction_x | direction_y | direction_z
-- | -- | -- | -- | -- | -- | --
1 | 0 | 0 | 0 | 1 | 0 | 0
2 | 0.1 | 0 | 0 | 1 | 0 | 0
3 | 0.2 | 0 | 0 | 1 | 0 | 0 

### sensor_structural_model_connection
#### `{sensor_name}_{structural_model_name}`
形態 | 形式 | 位置
-- | -- | --
textfile | csv | `/root/datadrive/data/sensor_structural_model_connection/{sensor_name}_{structural_model_name}.csv`
database | table | `sensor_structural_model_connection_{sensor_name}_{structural_model_name}`

*Example*

sensor_id | fe_elem_id | r1 | r2 | r3
-- | -- | -- | -- | --
1 | 10 | 0 | 0 | 1
2 | 10 | 0 | 0 | -1
3 | 11 | 0 | 0 | 1

### structural_analysis

#### structural_analysis_output
形態 | 形式 | 位置
-- | -- | --
textfile | csv | `/root/datadrive/data/structural_analysis/output.csv`
database | table | `structural_analysis_output`

*Example*

output_data_name | structural_model_name | model_component_type | coords_sys 
-- | -- | -- | --
ifem_displacement_x | plate | fe_node | global
ifem_displacement_y | plate | fe_node | global
ifem_displacement_z | plate | fe_node | global
ifem_strain_x | plate | fe_elem | local
ifem_strain_y | plate | fe_elem | local
ifem_strain_xy | plate | fe_elem | local

#### structural_analysis_output_time
形態 | 形式 | 位置
-- | -- | --
textfile | csv | `/root/datadrive/data/structural_analysis/output_time.csv`
database | table | `structural_analysis_output_time`

*Example*

table_no | ifem_displacement_x | ifem_displacement_y | ifem_displacement_z | ifem_strain_x  | ifem_strain_y | ifem_strain_xy
-- | -- | -- | -- | -- | -- | -- 
 1 | yyyyMMdd_HHmmss | yyyyMMdd_HHmmss |  yyyyMMdd_HHmmss |  yyyyMMdd_HHmmss |  yyyyMMdd_HHmmss |  yyyyMMdd_HHmmss

### structural_model

#### list
形態 | 形式 | 位置
-- | -- | --
textfile | csv | `/root/datadrive/data/structural_model/list.csv`
database | table | `structural_model_list`

*Example*

structural_model_name | model_type
-- | --
plate | fe

#### structural_model
形態 | 形式 | 位置
-- | -- | --
textfile | csv | `/root/datadrive/data/structural_model/{structural_model_name}_{model_component_type}.csv`
database | table | `structural_model_{structural_model_name}_{model_component_type}`

---

**point_cloud**
*Example*

- model_component_type: **point_cloud**

point_id | x | y | z | ...
-- | -- | -- | -- | --
1 | 0 | 0 | 0 | ...
2 | 1 | 0 | 0 | ...
3 | 0 | 1 | 0 | ...
4 | 1 | 1 | 0 | ...

----

 **fe**
*Example*

- model_component_type: **fe_node**

fe_node_id | x | y | z | ...
-- | -- | -- | -- | --
1 | 0 | 0 | 0 | ...
2 | 1 | 0 | 0 | ...
3 | 0 | 1 | 0 | ...
4 | 1 | 1 | 0 | ...

- model_component_type: **fe_elem**

fe_elem_id | elem_type | node_num | r3 | youngs_modulus | poissons_ratio | density | yield_stress | ...
-- | -- | -- | -- | -- | -- | -- | -- | -- |
1 | iQS4 | 4 | 0 | 206000 | 0.3 | 7.85e-9 | 315 |...

- model_component_type: **fe_connection**

fe_connection_id | fe_node_id | fe_elem_id | thickness
-- | -- | -- | --
1 | 1 | 1 | 0.1
2 | 2 | 1 | 0.1
3 | 3 | 1 | 0.1
4 | 4 | 1 | 0.1

- model_component_type: **fe_constraint**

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

- model_component_type: **fe_point_load**

fe_point_load_id | fe_node_id | coord_sys | load_type | x | y | z | load
-- | -- | -- | -- | -- | -- | --  | --
1 | 3 | global | force | 2 | 1 | 0 | 100
2 | 4 | global | moment | 0 | 0 | 1 | 100

- model_component_type: **fe_surface_load**

fe_surface_load_id | fe_elem_id | surface | coord_sys | load_type | x | y | z | load
-- | -- | -- | -- | --  | -- | -- | --  | --
1 | 1 | 5 | local | pressure | 0 | 0 | 1 | 100 

- model_component_type: **fe_body_load**

fe_surface_load_id | fe_elem_id | coord_sys | load_type | x | y | z | load
-- | -- | -- | -- | -- | -- | -- | -- 
1 | 1 | global | acceleration | 0 | 0 | 1 | 9.8

----

**graph**
*Example*

- model_component_type: **graph_node**

graph_node_id | x | y | z | ...
-- | -- | -- | -- | --
1 | 0 | 0 | 0 | ...
2 | 1 | 0 | 0 | ...

- model_component_type: **graph_edge**

graph_edge_id | connection1 | connection2 | ...
-- | -- | -- | -- 
1 | 1 | 2 | ...

### time_serise

#### `sensing_system_{sensor_name}_{measuring_quantity_name}_{time_stamp}`
形態 | 形式 | 位置
-- | -- | --
textfile | csv | `/root/datadrive/data/time_serise/sensing_system_{output_data_name}_{time_stamp}.csv`
database | table | `time_serise_sensing_system_{output_data_name}_{time_stamp}`

*Example*

time | {sensor_id} | ...
-- | -- | --
yyyyMMdd_HHmmss | 100 | ...
yyyyMMdd_HHmmss | 101 | ...

#### `structural_analysis_{sa_name}_{phisical_quantity_name}_{time_stamp}`
形態 | 形式 | 位置
-- | -- | --
textfile | csv | `/root/datadrive/data/time_serise/structural_analysis_{output_data_name}_{time_stamp}.csv`
database | table | `time_serise_structural_analysis_{output_data_name}_{time_stamp}`

*Example*

time | {fe_node_id} or {fe_elem_id} | ...
-- | -- | --
yyyyMMdd_HHmmss | 100 | ...
yyyyMMdd_HHmmss | 101 | ...
