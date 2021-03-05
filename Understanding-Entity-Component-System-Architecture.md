

Basic component
Architecture, Scripts
Is our realization of the Entity Component System architecture. A scene object (entity) consists of components, quite neat. A component can be everything from a video, shader or script.

![Basic Component](https://i.imgur.com/J96DBq6.png)

This picture shows what functions a script interfacing with our engine needs to realize.

OnInit(ctx)
After the engine revs up it starts initializing components So if you need to initialize some variables or do something before the scene has begun you should do this here. Ctx is short for context it contains everything on the object the component is inside of, for example, its size or position also it has information on the scene itself like its size.

OnStart()
What should the component or the scene object do when the scene has begun or when it was added or activated in the scene? Should it start to animate? Move around? Or start computing something? If you answered “Yes!” to any of these questions, then you should write your code in this function.

OnStop()
Similar to OnStart() just the opposite. If you need something happening when the object is disabled this is the place to realize your goal.