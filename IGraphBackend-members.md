To create a backend type, add a class to your project that implements this interface. Its two generic parameters are the graph entity type T and relation type P.

``` csharp
IEnumerable<T> Init(IEnumerable<object> targets, RelationsInspectorAPI api);
```
> This method is called after a new backend instance was created. Returned entities are used as roots for the graph construction. The **targets** parameter contains the objects to inspect. The **api** parameter allows the backend to make graph manipulations, like adding/removing entities or relations.

``` csharp
IEnumerable<Tuple<T, P>> GetRelated(T entity);
```
> Graph construction needs the other entities and relation types of all relations in which **entity** is the subject.

``` csharp
IEnumerable<Tuple<T, P>> GetRelating(T entity);
```
> Graph construction needs the other entities and relation types of all the relations in which **entity** is the object.

#### Graph modification

``` csharp
void CreateEntity(Vector2 position);
```
> UI wants to create a new entity at the given graph position.

``` csharp
void CreateRelation(T source, T target, P tag);
```
> UI wants to create a new relation with the given properties.

#### Content drawing

``` csharp
Rect DrawContent(T entity, EntityDrawContext drawContext);
```
> UI needs a rect, visually representing the given entity.

``` csharp
Color GetRelationColor(P relationTagValue);
```
> UI needs the color in which to paint the relation marker.

``` csharp
string GetEntityTooltip(T entity);
```
> UI needs a string to use as entity widget tooltip.

``` csharp
string GetTagTooltip(P tag);
```
> UI needs a string to use as relation widget tooltip.

``` csharp
Rect OnGUI();
```
> UI is being drawn. Backend gets a chance to draw its own controls. Returns the remaining space as rect. The graph is then drawn in that rect.

#### Other events

``` csharp
void OnEntityContextClick(IEnumerable<T> entities);
```
> UI got a context click on the given entities. Backend may want to show a menu.

``` csharp
void OnRelationContextClick(T source, T target, P tag);
```
> UI got a context click on the given relation's marker. Backend may wnat to show a menu.

``` csharp
void OnEntitySelectionChange(T[] selection);
```
> UI selection changed.

``` csharp
void OnUnitySelectionChange();
```
> Unity selected objects changed.
