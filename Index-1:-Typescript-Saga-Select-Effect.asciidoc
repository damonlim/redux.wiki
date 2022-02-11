Assuming you want to get a State data called cellViews, you can select any of the following procedure below:

1. (Most preferred)
Assumption: you know what is the cellViews type, eg: string array
Declare a function getCellViews:

+const getCellViews= (state: YourReduxState):string[] => state.cellViews;+

In your saga function, you can obtain the state.cellViews through this code:

+const cellViewsData:string[] = yield select(getCellViews);+

2. Use Typescript ReturnType
+const getViewArr = (state: YourReduxState) => state.cellViews;
type ViewArr = ReturnType<typeof getViewArr>;+

3. Wrap the select itself
+export function selectState<T>(myselector: (s:any) => T) {
  return select(myselector);
}+
