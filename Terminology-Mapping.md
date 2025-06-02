# Important top-level concepts

| GH1 | GH2 |Remark|
|---|---|---|
|GH_AssemblyInfo|Plugin|
|GH_AssemblyPriority||`Plugin` is initialized at the very first|
|GH_Document|Document|
|GH_DocumentObject|DocumentObject|
|GH_ActiveObject|ActiveObject|
|GH_InstanceDescription|Nomen|
|GH_ISerializable|IStorable|`GH_ISerializable.Read` is moved to implementing a constructor with a `IReader` parameter; `Write` to `Store`|

# Topic specific concepts
## Goo and Data

For a systematic walkthrough, refer to XXX.

| GH1 | GH2 |Remark|
|---|---|---|
|GH_Param<>|Parameter|
|GH_Goo<>||A major change to GH's data model. Datatrees and parameters wrap data directly.|
||Pear<> / IPear|... but a leaf node may be represented as a `Pear`: a combined type of data type, nullness, value and possible metadata.
|GH_Structure<>|Tree<> / Tree|Non-generic Tree is for heterogeneous data, like GH_Structure<IGH_Goo>
|GH_Structure<>.Branch|Twig<>|
|new GH_Goo<>|Garden.Pear|
|create a branch|Garden.ITwigFromXXX / TwigFromXXX<>|
|new GH_Structure<>|Garden.ITreeFromXXX / TreeFromXXX<>|

## Component
| GH1 | GH2 |Remark|
|---|---|---|
|GH_Component|Component|
|ComponentGuid|IoIdAttribute|The attribute is decorated at the component class level|
|RegisterInputParams|AddInputs|`GH_InputParamManager` to `InputAdder`
|RegisterOutputParams|AddOutputs|`GH_OutputParamManager` to `OutputAdder`
|GH_Exposure|Rank|
|AppendAdditionalMenuItems|AppendToInputPanel|GH2 uses "input panel" to gather component-specific settings|
|Get / SetValue|CustomValues.Get / Set|
|IGH_VariableParameterComponent||Component class must impl `CanCreateParameter`, `CanRemoveParameter` & `DoCreateParameter`.

## Component data access
| GH1 | GH2 |Remark|
|---|---|---|
|IGH_DataAccess|IDataAccess|
|GH_Component.AddRuntimeMessage|AddRemark / AddWarning / AddError|
|GetData|GetItem / GetPear<> / GetIPear|
|GetDataList|GetITwig / GetTwig<>|
|GetDataTree|GetTree / GetITree|
|SetData|SetItem / SetPear|
|SetDataList|SetTwig|
|SetDataTree|SetTree|
|CastFrom / CastTo|Impl static conversion methods in classes derived from `ConversionRepository`|

## Parameter
| GH1 | GH2 |Remark|
|---|---|---|
|GH_Param<>|Parameter|
|GH_DataAccess|Access|`item` to `Item`, `list` to `Twig`, `tree` to `Tree`

## UI
| GH1 | GH2 |Remark|
|---|---|---|
|GH_DocumentEditor|Editor|
|GH_Canvas|Canvas|
|GH_TagArtist||can be impled through `Canvas` events like `AfterPaintObjects`|