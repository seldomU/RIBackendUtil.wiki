A backend is a C# class that tells the Relations inspector (RI) what kind of relations it should display, how they should be displayed, and how the user should be allowed to modify them.

RI uses all types that live in the editor dll and implement [IGraphBackend](https://github.com/seldomU/RIBackendUtil/wiki/IGraphBackend-members) as backends. The utility classes shipped with the package contain basic implementations that you can build off of.

###Getting started
First, you need to decide on the type of your entities, relations and how to define a relation in your graph. As an example, we'll develop a GameObject hierarchy backend. It will accept GameObjects dragged from the hierarchy window and show their child GameObjects. In this case it seems straighforward:

- entity type: GameObject
- relation definition: an entity B is related to another entity A, if A's transform contains B's transform
- relation type: can be anything. We only have a single kind of relation (parent->child). With no other kind to distinguish it from, any type will do. We pick string, arbitrarily.


With that, we can implement our backend's first version.

``` csharp
using UnityEngine;
using RelationsInspector.Backend;
using System.Collections;
using System.Collections.Generic;

public class GameObjectHierarchyBackend : MinimalBackend<GameObject, string>
{
	public override IEnumerable<GameObject> GetRelatedEntities(GameObject entity)
	{
		// include sub-gameObjects
		foreach (Transform t in entity.transform)
			yield return t.gameObject;
	}
}
```

Save that to *Assets\Editor* or any other editor folder, wait for Unity to recompile the dll, and now it should be selectable in the RI. Drag in scene objects and you should see their hierarchy graph.

We derive from *MinimalBackend* (one of the utility classes) instead of *IGraphBackend*, because it contains default implementations of all interface members, and allows us to focus on the key properties: the entity- and relation type become generic arguments of the backend type, and the relation definition becomes the code of *GetRelatedEntities*.

In the following sections, we'll add more features to the backend.

###Extending your backend

#### Changing relations through context menus

Lets allow the user to modify the hierarchy by adding and removing relations. We'll do that with context menus for the entity and relation widgets. Add the following code:

``` csharp
using UnityEditor;
using RelationsInspector;
using System.Linq;

...

    public override void OnEntityContextClick( IEnumerable<GameObject> entities, GenericMenu menu )
    {
        menu.AddItem( new GUIContent( "Add relation" ), false, () => api.InitRelation( entities.ToArray(), null ) );
    }

    public override void CreateRelation( GameObject source, GameObject target, string tag )
    {
        target.transform.parent = source.transform;
        api.AddRelation( source, target, tag );
    }

    public override void OnRelationContextClick( Relation<GameObject, string> relation, GenericMenu menu)
    {
        menu.AddItem( new GUIContent( "Remove relation" ), false, () => DeleteRelation( relation.Source, relation.Target, relation.Tag ) );
    }

    void DeleteRelation( GameObject source, GameObject target, string tag )
    {
        target.transform.parent = null;
        api.RemoveRelation( source, target, tag );
    }
```

Removing a relation is straightforward. Our deletion function disconnects the GameObject transform and tells the API to remove the relation edge from the graph. 

Adding a relation requires one more step: the user has to select a second entity. That is handled by the **InitRelation** API call. **CreateRelation** is where we finally connect the transform and make the API add an edge to the graph.

#### Adding/Removing entites

Add this to the **OnEntityContextClick** handler:
``` csharp
menu.AddItem(new GUIContent("Delete entity"), false, () => { foreach (var e in entities) DeleteEntity(e); });
```
also add these functions:
```csharp
	public override void CreateEntity(Vector2 position)
	{
		var gameObject = new GameObject();
		api.AddEntity(gameObject, position);
	}

	void DeleteEntity(GameObject entity)
	{
		api.RemoveEntity(entity);
		GameObject.DestroyImmediate(entity);		
	}
```
Now you can use the context menu to remove entities and right click + control to create them.

#### Adding GUI controls
The **OnGUI** backend method lets us draw GUI controls to the window, and expects us to return a Rect, which will be used for drawing the graph. 

As an example control, we'll add a searchbar. We'll update the node selection based on the search string.

Add a variable ```string searchstring;``` to the class, also add this function:

``` csharp
	public override Rect OnGUI()
	{
		GUILayout.BeginHorizontal();
		{
			GUILayout.FlexibleSpace();
			EditorGUI.BeginChangeCheck();
			searchstring = EditorGUILayout.TextField(searchstring, GUI.skin.FindStyle("ToolbarSeachTextField"));
			bool resetSearchString = GUILayout.Button("", GUI.skin.FindStyle("ToolbarSeachCancelButton"));
			if (EditorGUI.EndChangeCheck())
			{
				if (resetSearchString)
				{
					searchstring = string.Empty;
					GUI.FocusControl(null);
				}

				if (string.IsNullOrEmpty(searchstring))
					api.SelectEntityNodes(x => { return false; });
				else
					api.SelectEntityNodes(x => (x as GameObject).name.Contains(searchstring));
			}
		}
		GUILayout.EndHorizontal();
		return BackendUtil.GetMaxRect();
	}
```