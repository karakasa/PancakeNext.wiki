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
|IGH_BakeAwareObject|IBakeAware|

# Topic specific concepts
## Goo and Data

For a systematic walkthrough, refer to [[Walkthrough of GH2's new data model]].

| GH1 | GH2 |Remark|
|---|---|---|
|GH_Goo<>||A major change to GH's data model. Datatrees and parameters wrap data directly.|
||Pear<> / IPear|... but a leaf node may be represented as a `Pear`:<br/>a combined type of data type, nullness, value and possible metadata.
|GH_Structure<>|Tree<> / Tree|Non-generic Tree is for heterogeneous data, like GH_Structure<IGH_Goo>
|tree branch|Twig<>|
|new GH_Goo<>|Garden.Pear|
|create a branch|Garden.ITwigFromXXX / TwigFromXXX<>|
|new GH_Structure<>|Garden.ITreeFromXXX / TreeFromXXX<>|
|GH_Goo<>.CastFrom / CastTo<>||Implement static conversion methods in classes derived from `ConversionRepository`

## Component
| GH1 | GH2 |Remark|
|---|---|---|
|GH_Component|Component|
|IGH_VariableParameterComponent||Component class must override `CanCreateParameter`, `CanRemoveParameter` & `DoCreateParameter`. `VariableParameterMaintenance` & `DoRemoveParameter` are optional.
|GH_TaskCapableComponent<>|`Component.Threading = ThreadingState.MultiThreaded;`|
|ComponentGuid|IoIdAttribute|The attribute is decorated at the component class level|
|Exposure|Nomen.Rank|
|Message|Label|
|ClippingBox|DisplayBounds()|
|Get / SetValue()|CustomValues.Get() / Set()|
|OnPingDocument()|Document|
|ExpireSolution()|Document.Solution.DelayedExpire(this)|
|ClearData()|State.Expire()|
|AddRuntimeMessage()|IDataAccess.AddRemark() / AddWarning() / AddError()|
|SolveInstance|Process|
|RegisterInputParams|AddInputs|`GH_InputParamManager` to `InputAdder`
|RegisterOutputParams|AddOutputs|`GH_OutputParamManager` to `OutputAdder`
|AppendAdditionalMenuItems|AppendToInputPanel|GH2 uses "input panel" to gather component-specific settings|
|BeforeSolveInstance|_BeforeProcess?_ / PreProcess|`BeforeProcess` method exists but it seems not called anywhere.|
|AfterSolveInstance|_PostProcessTree?_|Currently there's no per-component method. Use `PostProcessTree` as a workaround.
|RemovedFromDocument|IRemovalAware|
|DrawViewportMeshes|DisplayFaces|
|DrawViewportWires|DisplayWires|
|IGH_InitCodeAware|IInitCodeAware|Supports syntax like `panel=XXX` that initializes components with data from the search box|

## Component data access
| GH1 | GH2 |Remark|
|---|---|---|
|IGH_DataAccess|IDataAccess|
|GetData()|GetItem / GetPear<> / GetIPear|
|GetDataList()|GetITwig / GetTwig<>|
|GetDataTree()|GetTree / GetITree|
|SetData()|SetItem / SetPear|
|SetDataList()|SetTwig|
|SetDataTree()|SetTree|
|DisableGapLogic()||If your plugin relies on this, you need to handle the behavior manually.|
|Iteration|Index|

## Parameter
| GH1 | GH2 |Remark|
|---|---|---|
|GH_Param<>|Parameter|
|GH_DataAccess|Access|`item` to `Item`, `list` to `Twig`, `tree` to `Tree`
|PreferredCast (from string)|TryParseTypedValue|
|Param_Integer.AddNamedValue()|Presets.Add()|All parameter types can have presets. Use <kbd>Presets Picker</kbd> component to choose one. Each parameter may have different presets.|
|GH_PersistentParam<>||All params are persistent now|
|GH_PersistentParam<>.SetPersistentData()|Parameter<>.Set()|
|GH_PersistentGeometryParam<>|_BakeAwareParameter<>?_|They are quite different
|IGH_GeometricGoo||Recommends to get data as Pears and processes them accordingly or use built-in helper method to manipulate them.
|Optional|Requirement|
|VolatileData|State.Data|

## UI
| GH1 | GH2 |Remark|
|---|---|---|
|GH_DocumentEditor|Editor|
|GH_Canvas|Canvas|
|GH_TagArtist||can be impled through `Canvas` events like `AfterPaintObjects`|
|Instances.CanvasCreated||Currently there's no documented way to listen to UI creation being completed.<br/>Pancake creates a background Task to do so.|

## Others
| GH1 | GH2 |Remark|
|---|---|---|
|IGH_UpgradeObject|IUpgradeGh1Component / IUpgradeGh1Object / IUpgradeGh1Parameter|
|GH_Document.RequestAbortSolution()|Solution.Cancelled()|