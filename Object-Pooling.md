### Use
- Attach `PoolManager` to scene (don't destroy)

![Screenshot 2024-05-17 114620](https://github.com/wolf-package/unity-common/assets/102142404/c97146c5-3ca6-4fee-b814-519df73a0b07)

Example

```csharp

    public GameObject prefab;

    private GameObject ins;

    void SpawnIns()
    {
        ins = PoolManager.Instance.Spawn(prefab);
    }

    void DeSpawnIns()
    {
        PoolManager.Instance.DeSpawn(ins);
    }

```

Or 

```csharp

    public GameObject prefab;

    private GameObject ins;

    void SpawnIns()
    {
        ins = prefab.Spawn();
    }

    void DeSpawnIns()
    {
        ins.DeSpawn();
    }

```