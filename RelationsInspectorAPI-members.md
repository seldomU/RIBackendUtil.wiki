This API makes Relations inspector functionality accessible to your code. Backend classes get an API object with the `Init` method, external tools can use the `GetAPI` method of `RelationsInspectorWindow`.

``` csharp
void ResetTargets(object[] targets);
```
> Clears the current graph and creates a new one for the given targets.

``` csharp
void AddTargets(object[] targets);
```
> Clears the current graph and creates a new one for the union of existing and added targets.

``` csharp
object[] GetTargets()
```
> Returns the current target objects.

``` csharp
void SetBackend(Type backendType);
```
> Enforces selection of the given backend type.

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
void SelectEntityNodes(System.Predicate<object> doSelect);
```
> Makes the window select graph nodes according to the predicate.

#### Graph manipulation
``` csharp
void AddEntity(object entity, Vector2 position);
```
> Adds the entity to the graph. The position is in graph coordinates, not window coordinates. If unsure, pass Vector2.zero.

``` csharp
void RemoveEntity(object entity);
```
> Removes entity and all its relations from the graph.

``` csharp
void ExpandEntity(object entity);
```
> Add relations of the given entity that have been hidden before, either due to the graph size limit or folding.

``` csharp
void FoldEntity(object entity);
```
> Remove relations of the given entity. This will not affect relations that connect the entity to one of the target entities.

``` csharp
void AddRelation(object sourceEntity, object targetEntity, object tag);
```
> Adds relation between the given entities to the graph.

``` csharp
void RemoveRelation(object sourceEntity, object targetEntity, object tag);
```
> Removes the specified relation from the graph. If multiple matching relations exist, only the first one found will be removed.

``` csharp
void InitRelation(object[] sourceEntity, object tag);
```
> Makes the UI initiate the creation of a new relation. The user then gets to pick the target entity, which will result in call to the backend's `CreateEntity`.

``` csharp
object[] FindRelations(object entity);
```
> Returns all relations the entity is involved in.