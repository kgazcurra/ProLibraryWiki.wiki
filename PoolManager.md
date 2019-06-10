An **object pool** is a **design pattern** that stores a set of objects that are ready to use. A client of the pool will request an object from the pool (**AcquireObject**) and perform operations on the returned object. When the client has finished, it returns the object to the pool (**Dispose**) rather than destroying it.

The **PoolManager** facilitates the **creation** and **configuration** of an object pool. 

## Properties

* _**destroyOnLoad**_ - Whether or not this Pool is destroyed when a Scene is loaded.
* _**initialQuantity**_ - The amount of GameObjects that will initially be created when the game starts.
* _**prefab**_ - The prefab of the GameObject that will be instantiated.

## Methods

* _**GetInstance(string poolName)**_ - Returns a PoolManager by its GameObject's name.
* _**AcquireObject(Vector3 position, Quaternion rotation)**_ - Acquires an object from the pool, while asigning it its position and rotation.
* _**Dispose(IPoolObject poolObject)**_ - Returns an object to the pool.

## Youtube Tutorial

[![Click here to watch](https://i.imgur.com/p45R2h1.png)](https://www.youtube.com/watch?v=SB2sm_l19iU)

## Getting Started

First of all, we need to create an empty GameObject

[[https://github.com/kgazcurra/ProLibraryWiki/blob/master/PoolManager/1.PNG|alt=ProLibrary]]

Now rename it to whatever you want, in this example we're making a BulletPool, so that'll be its name. Remember this name, it is important to access this pool later.

Then we add the component "PoolManager" to it
[[https://github.com/kgazcurra/ProLibraryWiki/blob/master/PoolManager/2.PNG|alt=ProLibrary]]

As we can see, PoolManager has 2 parameters, _**initialQuantity**_ (the amount of GameObjects that will initially be created when the game starts) and _**prefab**_ (the prefab of the GameObject that will be instantiated). For this example, we'll let initialQuantity in its default value(5) and we'll be focusing on the prefab.

Now, we can't just put any prefab in there, it has to be a GameObject containing a script that inherits from both MonoBehaviour and [IPoolObject](https://github.com/kgazcurra/ProLibraryWiki/wiki/IPoolObject). So, we create one.

First of all, we make sure we are importing the Pool and the Managers namespace:

```c#
using KennethDevelops.ProLibrary.Managers;
using KennethDevelops.ProLibrary.DataStructures.Pool;
```
Then we can inherit from MonoBehaviour and implement the interface [IPoolObject](https://github.com/kgazcurra/ProLibraryWiki/wiki/IPoolObject).

```c#
public class Bullet : MonoBehaviour, IPoolObject{
    
    public void OnAcquire()
    {

    }

    public void OnDispose()
    {
    
    }
    
}
```

We can see that when implementing [IPoolObject](https://github.com/kgazcurra/ProLibraryWiki/wiki/IPoolObject) we are implementing the methods _OnAcquire()_ and _OnDispose()_. The first will be called every time the GameObject is retrieved from the pool and the second will be called every time it is about to be disabled and return to the pool.

But before focusing on that, we'll add some code to make the bullet move:

```c#
public class Bullet : MonoBehaviour, IPoolObject{
    
    public float speed;
    
    void Update()
    {
        transform.position += transform.forward * speed * Time.deltaTime;
    }

    public void OnAcquire()
    {

    }

    public void OnDispose()
    {
    
    }
    
}
```

Ok, so that'll make our bullet move successfully... But we don't want it to move to infinity, we want it to be **disposed** after the bullet is out of sight. Now, there's multiple ways to approach this but for now we're making a Coroutine that after some time will call the PoolManager and dispose itself from the pool. And we have the perfect tool for that in ProLibrary: [WaitForSecondsAndDo](https://github.com/kgazcurra/ProLibraryWiki/wiki/WaitForSecondsAndDo)

First, we import the WaitForSecondsAndDo's namespace:

```c#
using KennethDevelops.ProLibrary.Util;
```

And then we can focus on the Bullet's script:

```c#
public class Bullet : MonoBehaviour, IPoolObject{
    
    public float speed;
    public float secondsToDestroy = 2;

    private Coroutine _disposeCoroutine;

    
    void Update()
    {
        transform.position += transform.forward * speed * Time.deltaTime;
    }

    public void OnAcquire()
    {
        _disposeCoroutine = StartCoroutine(new WaitForSecondsAndDo(secondsToDestroy, DisposeBullet));
    }

    private void DisposeBullet()
    {
        PoolManager.GetInstance("BulletPool").Dispose(this);
    }

    public void OnDispose()
    {
        if (_disposeCoroutine != null) StopCoroutine(_disposeCoroutine);
    }
    
}
```

To go a little slower, first we added a public variable to define how much time to wait till the bullet is disposed:

```c#
    public float secondsToDestroy = 2;
```

Then, we want to start the coroutine every time the Bullet is spawned:

```c#
    public void OnAcquire()
    {
        _disposeCoroutine = StartCoroutine(new WaitForSecondsAndDo(secondsToDestroy, DisposeBullet));
    }
```

We use the [WaitForSecondsAndDo](https://github.com/kgazcurra/ProLibraryWiki/wiki/WaitForSecondsAndDo) utility and we pass it the time we want it to wait (secondsToDestroy) and the function that will dispose the bullet (DisposeBullet).

To dispose the bullet we get the PoolManager with the name of its GameObject, earlier we named it "BulletPool". Then we execute the method Dispose and pass it the [IPoolObject](https://github.com/kgazcurra/ProLibraryWiki/wiki/IPoolObject) we want to return to the pool, in this case, the same instance of Bullet that's executing the function: _this_.

```c#
    private void DisposeBullet()
    {
        PoolManager.GetInstance("BulletPool").Dispose(this);
    }
```

And when we dispose the bullet, we want to stop the coroutine in case it's still running. This is in case the bullet may be disposed for other reasons, like it being destroyed because it collided with something. Right now we're not going to focus on damage and collisions, but it's a good practice to prevent these scenarios from an early stage.

```c#
    public void OnDispose()
    {
        if (_disposeCoroutine != null) StopCoroutine(_disposeCoroutine);
    }
```

Now that we finally finished making our Bullet script, we attach it to a prefab and put that prefab in the PoolManager:

[[https://github.com/kgazcurra/ProLibraryWiki/blob/master/PoolManager/3.PNG|alt=ProLibrary]]

[[https://github.com/kgazcurra/ProLibraryWiki/blob/master/PoolManager/4.PNG|alt=ProLibrary]]

And if we hit "Play" we'll see that the Pool successfully instantiates the amount of Bullets we told it to at the start of the game:

[[https://github.com/kgazcurra/ProLibraryWiki/blob/master/PoolManager/5.PNG|alt=ProLibrary]]

Now, what kind of game is it if we can't even fire those bullets, right? So we'll go into the main character's script and make it able to shoot through the PoolManager.

We have our simple Player script here, which is only able to rotate. We also have the position from which we'll spawn bullets (bulletSpawn).

```c#
public class Player : MonoBehaviour{

    public float rotateAngle = 1;
    public Transform bulletSpawn;
	
    void Update()
    {
        Rotate(Input.GetAxisRaw("Horizontal"));
    }
	
    private void Rotate(float axis)
    {
        var rotation = Quaternion.AngleAxis(axis * rotateAngle, Vector3.up);
        transform.forward = rotation * transform.forward;
    }
	
}
```

Now, to shoot Bullets we first need to access to the PoolManager, our "BulletPool". For this we import PoolManager's namespace:

```c#
using KennethDevelops.ProLibrary.Managers;
```

And then we can access the PoolManager:

```c#
var pool = PoolManager.GetInstance("BulletPool");
```

Then we can tell it to give us one object from the pool and specify the position and rotation it will have when it's spawned:

```c#
pool.AcquireObject<Bullet>(bulletSpawn.position, transform.rotation);
```
The method "AcquireObject()" also returns the Bullet instance so we can perform many more operations to the returned [IPoolObject](https://github.com/kgazcurra/ProLibraryWiki/wiki/IPoolObject), but that won't be necessary for this guide.

Now we just tell it to shoot when we press the space key and there we go:

```c#
public class Player : MonoBehaviour{

    public float rotateAngle = 1;
    public Transform bulletSpawn;
	
    void Update()
    {
        Rotate(Input.GetAxisRaw("Horizontal"));
        
        if (Input.GetKeyDown(KeyCode.Space))
        {
            var pool = PoolManager.GetInstance("BulletPool");
            pool.AcquireObject<Bullet>(bulletSpawn.position, transform.rotation);
        }
    }
	
    private void Rotate(float axis)
    {
        var rotation = Quaternion.AngleAxis(axis * rotateAngle, Vector3.up);
        transform.forward = rotation * transform.forward;
    }
	
}
```

And here we have it, a totally functional BulletPool working with ProLibrary's PoolManager. You can see that after 2 seconds have passed the Bullets dispose themselves.

Also, you can clearly see that when the Player asks for more Bullets than the Pool has, the PoolManager instantiates even more.

[[https://github.com/kgazcurra/ProLibraryWiki/blob/master/PoolManager/6.gif|alt=ProLibrary]]

## See Also

* [Wikipedia - Object Pool pattern](https://en.wikipedia.org/wiki/Object_pool_pattern)
* [ProLibrary - IPoolObject](https://github.com/kgazcurra/ProLibraryWiki/wiki/IPoolObject)