# Type names

| GH1 | GH2 |Remark|
|---|---|---|
|GH_Component|Component|
|GH_InstanceDescription|Nomen|
|GH_InputParamManager|InputAdder|
|GH_OutputParamManager|OutputAdder|
|GH_Exposure|Rank|
|GH_ISerializable|IStorable|`GH_ISerializable.Read` is moved to having a constructor with a `IReader` parameter|
|IGH_DataAccess|IDataAccess|

# Members
| GH1 | GH2 |Remark|
|---|---|---|
|RegisterInputParams|AddInputs|
|RegisterOutputParams|AddOutputs|
|ComponentGuid|IoIdAttribute|
|AddRuntimeMessage|IDataAccess.Remark / Warning / Error|
|IGH_DataAccess.GetDataList|IDataAccess.GetITwig / GetTwig<>|