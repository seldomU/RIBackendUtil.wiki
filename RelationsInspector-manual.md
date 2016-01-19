The RelationsInspector is a Unity editor extension that lets the user visualize and edit relations between all kinds of project data. It will be called *RI* in this manual, to avoid confusion with Unity's inspector window.

![screenshots](http://i.imgur.com/1OgxgAF.gif "some screenshots")

Each kind of relation graph is driven by a [backend](https://github.com/seldomU/RIBackendUtil/wiki/Backend-development) class. A backend defines what relations to show for a specific object type.

Using the RI
-------------------
Typically, you drag and drop some assets (the target objects) into the RI window. The RI will pick a backend that fits their types and show a graph made by the backend from your target objects. If the auto-selected backend is not the one you want, you'll find a dropdown in the toolbar where you can choose between all backends that fit your target types.
Alternatively, you can use the [API](https://github.com/seldomU/RIBackendUtil/wiki/RelationsInspectorAPI-members) to set target objects and pick the backend type from within your tool code. 

The toolbar also contains these controls:

* buttons for navigating back and forth through the graphs you opened
* a **Clear** button, that will reset the window
* a **Rebuild** button, that will generate a new graph from the current target objects
* a **Relayout** button, that will re-run the layout algorithm on the current graph
* a **Layout** selector, that lets you arrange the graph in a tree layout, if applicable
* a **Entity widget** selector, that offers two ways of displaying entity nodes
* a menu that contains settings and usefull links

The rest of the window contains the graph and its minimap, as well as  backend-specific GUI controls, if there are any. The graph area responds to the following inputs:

* dragging objects into the window makes them the new inspection targets. If *control* is held down at the same time, the objects are added to the existing inspection targets.
* moving the mouse wheel zooms in and out. When holding down *control* or *shift* the zoom will only affect the horizontal or vertical axis
* dragging the graph-area while the right mouse button is pressed, shifts the graph
* clicking into the minimap makes the window focus on the clicked location
* left-clicking an entity widget will select it. Pressing control at the same time adds the entity to the existing selection.
* dragging the graph-area while the left mouse button is pressed, selects all entities in the drag area
* right clicking on entity- and relation widgets may open a context menu, allowing the folding/expanding of subgraphs as well as backend-specific actions

### Skin
RI ships with a light and a dark skin, which fit in with Unity's two skins. Each skin contains style settings for the entity widget, relations and the minimap. You can access the active skin through the gears menu (far right on the toolbar) or find them at `Assets/RelationsInspector/Editor/RelationsInspectorResources`. Since backends have full control over drawing the entity widget, they may choose to ignore the skin. By default, the selected nodes are marked by a blue or yellow outline, expandable nodes are marked by a red outline.

### Settings
The following configuration options are available in the gears menu, and at `Assets/RelationsInspector/Editor/RelationsInspectorResources/Settings`
* **Cache layouts** if enabled, the layout of graphs you had opened before will be restored. Otherwise the default layout will be generated each time a graph is loaded.		
* **Max graph nodes** At this threshold the graph generator will stop expanding nodes, to accomodate CPU and screen space limitations. The threshold is also applied to each manual node expansion.
* **Tree root location** Determines in which direction the graph grows, when tree layout is used.
* **Show minimap** Whether or not to display the minimap.
* **Minimap location** Where to display the minimap.
* **Log to console** If enabled, the window's log messages are forwared to Unity's logger.
* **Invert zoom** Toggles the mousewheel zoom direction.