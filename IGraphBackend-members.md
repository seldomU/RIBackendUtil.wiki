To create a backend type, add a class to your project that implements this interface. Its two generic parameters are the graph entity type T and relation type P.

``` csharp
void Awake( GetAPI getAPI )
```
> Called by the backend constructor. Calling getAPI(1) returns a [RelationsInspectorAPI](https://github.com/seldomU/RIBackendUtil/wiki/RelationsInspectorAPI-members) object which allows the backend to make graph manipulations, like adding/removing entities or relations, changing the inspection targets or the active backend.

``` csharp
IEnumerable<T> Init(object target);
```
> This method generates graph entities from a target object, typically by just casting it. It is called after Awake, for each target object. 

``` csharp
IEnumerable<Relation<T, P>> GetRelations(T entity);
```
> Returns the relations which the given **entity** is a part of. It is used to grow the graph from the seed entities.
Any relation can be returned by either its source or target entity or both.

#### Graph modification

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
void OnEntityContextClick(IEnumerable<T> entities, GenericMenu contextMenu);
```
> UI got a context click on the given entities. Items can be added to the given context menu.

``` csharp
void OnRelationContextClick(Relation<T,P> relation, GenericMenu contextMenu);
```
> UI got a context click on the given relation's marker. Items can be added to the given context menu.

``` csharp
void OnEntitySelectionChange(T[] selection);
```
> UI selection changed.

``` csharp
void OnUnitySelectionChange();
```
> Unity selected objects changed.

``` csharp
void OnDestroy();
```
> Backend object is about to be destroyed.

``` csharp
void OnCommand(string command)
```
> A command event has been sent to the Relations inspector window. Use this to allow your own tool code to talk to your backend.