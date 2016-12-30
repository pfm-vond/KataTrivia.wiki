## Register Container Itself Using Autofac

Ok so my code contained this :

`public void Add(string playerName)
        {
            var player = DependencyInjectionProvider.Builder.Resolve<IPlayer>();
            ...`

Don't like that IPlayerPool use DependencyInjectionProvider but can't manage to find a way to avoid it
in a perfect world I would like to auto inject a fresh instance of IPlayer
in a method like Add(string playerName, IPlayer player)
maybe a implicit cast from string could do the trick but I would have this line in the implicit cast
moreover the magic of auto cast would hide the creation of the Iplayer object,
wich would make the code difficult to understand. Anyway that where my thought are now will see in a future 
if i understand more clearly autofac.
Maybe I could autoInject the Container itself in the constructor this way IPlayerPool Will not know the DependencyInjectionProvider class

But instead Autofac Allow you to inject at creation a scope named ILifetimeScope that allow you to call the injector without the class had to knew it. That was what I was looking for.