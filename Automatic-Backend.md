The RelationsInspector comes with a set of attributes that allow you to inspect objects without writing a [backend class](https://github.com/seldomU/RIBackendUtil/wiki/Backend-development) for their type. The attributes are:

* `AutoBackend `-- indicates that RI should make an automatic backend for the marked type
* `Related `--  indicates that the marked object(s) are related to this object
* `Relating `-- indicates that the marked object(s) are relating to this object

Here is a simple example of an item upgrade type, where each object unlocks a number of dependent items.

``` csharp
using UnityEngine;
using System.Collections.Generic;
using RelationsInspector.Backend.AutoBackend;

[AutoBackend]
public class Upgrade : MonoBehaviour
{    
    [Related]
    public List<Upgrade> unlockedUpgrade; 
    public int attackStrength;
}
```

With that, you can now inspect objects of your type. The backend dropdown list will contain an entry named "RIAutoBackend of YOURTYPENAME".