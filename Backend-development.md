A backend is a C# class that tells the RelationsInspector (RI) what kind of relations it should display, how they should be displayed, and how the user should be allowed to modify them.

RI ships with a few example backends, but for your own classes and usecases, you may need to define new backends. The following guide shows you how to do that. By extending the default backend and with the help of utility classes, you can easily pick and choose which backend features you want to customize. If you don't want to implement a backend for your types, try an [auto-generated](https://github.com/seldomU/RIBackendUtil/wiki/Automatic-Backend) one.

###Getting started
First, you need to decide on the type of your entities, relations and how to define a relation in your graph. As an example, we'll develop a GameObject hierarchy backend. It will accept GameObjects dragged from the hierarchy window and show their child GameObjects. In this case it seems straighforward:

- entity type: GameObject
- relation definition: an entity B is related to another entity A, if A's transform contains B's transform
- relation type: can be anything. We only have a single kind of relation (parent->child). With no other kind to distinguish it from, any type will do. We pick string, arbitrarily.


With that, we can implement our backend's first version.

``` csharp
using UnityEngine;
using System.Collections.Generic;
using RelationsInspector;
using RelationsInspector.Backend;

public class TestBackend1 : MinimalBackend<GameObject, string>
{
	public override IEnumerable<Relation<GameObject, string>> GetRelations( GameObject entity )
	{
		// parent -> entity
		if ( entity.transform.parent != null )
			yield return new Relation<GameObject, string>( entity.transform.parent.gameObject, entity, string.Empty );

		// entity -> children
		foreach ( Transform t in entity.transform )
			yield return new Relation<GameObject, string>( entity, t.gameObject, string.Empty );
	}
}
```

Save that to *Assets\Editor* or any other editor folder, wait for Unity to recompile the dll, and now it should be selectable in the RI. Drag scene objects into the window and you should see their hierarchy graph.

We derive from *MinimalBackend* (one of the utility classes) instead of implementing *[IGraphBackend](https://github.com/seldomU/RIBackendUtil/wiki/IGraphBackend-members)* directly, because it contains default implementations of all interface members, and allows us to focus on the key properties: the entity- and relation type become generic arguments of the backend type, and the relation definition becomes the code of *GetRelations*.

In the following sections, we'll add more features to the backend.

###Extending your backend

#### Changing relations through context menus

Lets allow the user to modify the hierarchy by adding and removing relations. We'll do that with context menus for the entity and relation widgets. Add the following code:

``` csharp
using UnityEngine;
using UnityEditor;
using System.Collections.Generic;
using System.Linq;
using RelationsInspector;
using RelationsInspector.Backend;

...

	public override void OnEntityContextClick( IEnumerable<GameObject> entities, GenericMenu menu )
	{
		menu.AddItem( new GUIContent( "Add as child" ), false, () => api.InitRelation( entities.ToArray() ) );
	}

	public override void CreateRelation( GameObject source, GameObject target)
	{
		Undo.SetTransformParent( target.transform, source.transform, "Adding as child" );
		EditorUtility.SetDirty( source );
		EditorUtility.SetDirty( target );
		api.AddRelation( source, target, string.Empty );
	}

	public override void OnRelationContextClick( Relation<GameObject, string> relation, GenericMenu menu )
	{
		menu.AddItem( new GUIContent( "Un-child" ), false, () => DeleteRelation( relation.Source, relation.Target, relation.Tag ) );
	}

	void DeleteRelation( GameObject source, GameObject target, string tag )
	{
		Undo.SetTransformParent( target.transform, null, "Un-childing" );
		EditorUtility.SetDirty( source );
		EditorUtility.SetDirty( target );
		api.RemoveRelation( source, target, tag );
	}
```
[(Complete file)](https://gist.github.com/seldomU/1166a89a6206894b5629)

Removing a relation is straightforward. Our deletion function disconnects the GameObject transform and tells the API to remove the relation edge from the graph. 

Adding a relation requires one more step: the user has to select a second entity. That is handled by the *InitRelation* API call. *CreateRelation* is where we finally connect the transform and make the API add an edge to the graph.

Depending on your usecase, there could be constraints on how entities can be related. The scene hierarchy does not allow the child of a gameobject to also be it's parent, or gameobjects to be their own parents. You have to enforce all such constraints in *CreateRelation*. Without such restictions, RI will happily any of the following: objects being related to themselves, multiple relations between a pair of objects, cyclic relations, disjoint subgraphs, object without relations.

#### Adding a toolbar and GUI controls
The *OnGUI* backend method lets us draw GUI controls to the window, and expects us to return a Rect, describing the remaining space, which will be used for drawing the graph. 

As an example control, we'll add a searchbar. We'll update the node selection based on the search string.

Add a variable ```string searchstring;``` to the class, also add this function:

``` csharp
    public override Rect OnGUI()
    {
        GUILayout.BeginHorizontal( EditorStyles.toolbar );
        {
            GUILayout.FlexibleSpace();
            searchstring = BackendUtil.DrawEntitySelectSearchField( searchstring, api );
        }
        GUILayout.EndHorizontal();
        
        return base.OnGUI();
    }
```
[(Complete file)](https://gist.github.com/seldomU/170de2c4634fcae5f3bf)

Here we use the searchfield utility, which update the entity selecting through the api for us, based on the value of *searchstring*. At the end *base.OnGUI* calculates the remaining window space for us.

#### Adding/Removing entites
You can add existing objects by dragging them into the RI window while holding down the CTRL key or passing them to the AddTargets or AddEntity API calls. The window toolbar is a good place for entity creation controls. Add this to your OnGUI method body:
``` csharp
    if ( GUILayout.Button("Add GameObject", EditorStyles.toolbarButton, GUILayout.ExpandWidth( false )) )
    {                    
       api.AddEntity( new GameObject(), Vector2.zero );
    }
```

Entity deletion is best done as a  *OnEntityContextClick* handler:
``` csharp
menu.AddItem(new GUIContent("Delete entity"), false, () => { foreach (var e in entities) DeleteEntity(e); });
```
Add this function:
```csharp
	void DeleteEntity( GameObject entity )
	{
		api.RemoveEntity( entity );
		Undo.DestroyObjectImmediate( entity );
	}
```
[(Complete file)](https://gist.github.com/seldomU/c7f3caa78d10d6b3491a)

Unity cleans up the broken transform references that result from removing a GameObject. For other entity types, you have to do this yourself: use the API's FindRelations method and clean them all up before removing the entity, like it's done [here](https://github.com/seldomU/RIBackendUtil/blob/master/ScriptableObjectBackend.cs#L101).

### Node Widget UI

The Backend is responsible for drawing the node widgets, it gets a DrawContent call for each node on the screen. That call comes with the node's entity, position and number of other parameters. It expects a Rect in return, which is used as the widget's bounding box when handling mouse events.

The default implementation of MinimalBackend looks like this:
``` csharp
	public virtual Rect DrawContent( T entity, EntityDrawContext drawContext )
	{
		return DrawUtil.DrawContent( GetContent( entity ), drawContext );
	}
```

It maps the node's entity to a GUIContent and passes it to DrawContent, which will create a rect or circle widget from it. if you only need to customize the widget's icon, label or tooltip, simply overwrite GetContent:
``` csharp
	public override GUIContent GetContent( T entity )
	{
		return new GUIContent(YourLabel, YourIcon, YourTooltip);
	}
```

If you want to draw anything other than GUIContent, you can draw your controls on top of the default rect and cicle containers by using the `DrawCircleAndOutline` and `DrawBoxAndBackground` utility methods. For example, this widget shows a slider control for the selected GameObject's layer value:

``` csharp
	public override Rect DrawContent( GameObject entity, EntityDrawContext drawContext )
	{
		// for unselected rects and all circle widgets, draw them the default way
		if ( drawContext.widgetType == EntityWidgetType.Circle || !drawContext.isSelected )
			return DrawUtil.DrawContent( GetContent( entity ), drawContext );

		// draw a slider in the rect widget

		// calculate the required area
		var sliderExtents = new Vector2( 155, 16 );
		var paddedSliderExtents = sliderExtents + 2 * new Vector2( 6, 6 );    // padding

		// draw background box
		var widgetRect = Util.CenterRect( drawContext.position, paddedSliderExtents );
		DrawUtil.DrawBoxAndBackground( widgetRect, drawContext );

		// draw the slider inside it
		EditorGUIUtility.labelWidth = 40;
		entity.layer = EditorGUI.IntSlider( Util.CenterRect( widgetRect.center, sliderExtents ), "Layer", entity.layer, 0, 31 );

		return widgetRect;
	}
```



#### Layout caching
RI can restore the layout of graphs you had opened before. By default, it will do that only for backends that use Unity objects as entities, where it can rely on unique IDs. If you want to overwrite the default behaviour for your backend, for example because you expect the graph contents to change significantly between views, you can put the SaveLayout attribute on your backend class. `[SaveLayout( false )]` will disable layout saving, `[SaveLayout( true )]` will enable it, even for entity types that are not Unity objects.