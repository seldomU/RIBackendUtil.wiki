This API makes Relations inspector functionality accessible to your code. Backend classes get an API object by calling getAPI(1) in their `Awake` method, external tools can use the `GetAPI` method of `RelationsInspectorWindow`. In both cases the returned object is of type RelationsInspectorAPI.

``` csharp
void ResetTargets(object[] targets, bool delayed = true );
```
> Clears the current graph and creates a new one for the given targets. If `delayed` is true, execution happens during the next update.

``` csharp
void AddTargets(object[] targets, bool delayed = true );
```
> Clears the current graph and creates a new one for the union of existing and added targets. If `delayed` is true, execution happens during the next update.

``` csharp
object[] GetTargets()
```
> Returns the current target objects.

``` csharp
void SetBackend(Type backendType, bool delayed = true );
```
> Enforces selection of the given backend type. If `delayed` is true, execution happens during the next update.

``` csharp
void Repaint();
```
> Draws a fresh view of the graph.

``` csharp
void Rebuild();
```
> rebuild the graph from its current target objects

``` csharp
void Relayout();
```
> redo the layout of the current graph

``` csharp
void SelectEntityNodes(System.Predicate<object> doSelect, bool delayed = true );
```
> Makes the window select graph nodes according to the predicate. If `delayed` is true, execution happens during the next update.

#### Graph manipulation
``` csharp
void AddEntity(object entity, Vector2 position, bool delayed = true );
```
> Adds the entity to the graph. The position is in graph coordinates, not window coordinates. If unsure, pass Vector2.zero. If `delayed` is true, execution happens during the next update.

``` csharp
void RemoveEntity(object entity, bool delayed = true );
```
> Removes entity and all its relations from the graph. If `delayed` is true, execution happens during the next update.

``` csharp
void ExpandEntity(object entity, bool delayed = true );
```
> Add relations of the given entity that have been hidden before, either due to the graph size limit or folding. If `delayed` is true, execution happens during the next update.

``` csharp
void FoldEntity(object entity, bool delayed = true );
```
> Remove relations of the given entity. This will not affect relations that connect the entity to one of the target entities. If `delayed` is true, execution happens during the next update.

``` csharp
void AddRelation(object sourceEntity, object targetEntity, object tag, bool delayed = true );
```
> Adds relation between the given entities to the graph. If `delayed` is true, execution happens during the next update.

``` csharp
void RemoveRelation(object sourceEntity, object targetEntity, object tag, bool delayed = true );
```
> Removes the specified relation from the graph. If multiple matching relations exist, only the first one found will be removed. If `delayed` is true, execution happens during the next update.

``` csharp
void InitRelation(object[] sourceEntity, object tag, bool delayed = true );
```
> Makes the UI initiate the creation of a new relation. The user then gets to pick the target entity, which will result in call to the backend's `CreateEntity`. If `delayed` is true, execution happens during the next update.

``` csharp
object[] FindRelations(object entity);
```
> Returns all relations the entity is involved in.