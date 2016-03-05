#Cache
The Octopus Cache can be used to store variables that you will need to access later.
The cache improves performance by removing the need to perform the same function multiple times.

##Methods

**setValue(key, value, persistent)**

Used to store a value in the Octopus cache

| Parameter | Data type | Description |
| --- | --- | --- |
| key | String | The key to save the value under. This value can be retrieved using Cache.getValue(key) |
| value | any | The value to store in the cache. This can be retrieved using Cache.getValue(key) |
| persistent | boolean | By default the cache is reset at the end of each frame. If persistent is set to true, then this value will be stored in the cache until manually removed. |

Example usage

```
Cache.setValue('active_objects', objects)
```

***

**getValue(key, persistentCacheOnly)**

Used to retrieve a value from the Octopus cache

| Parameter | Data type | Description |
| --- | --- | --- |
| key | String | The key to search for. Returns null if there is no entry in the cache. |
| persistentCacheOnly | boolean | By default getValue will check the per-frame cache, then check the persistent cache if no value is found. If this is set to true then getValue will only check the persistent cache. |

Example usage
```
var objects = Cache.getValue('active_objects')
```

***

**clearCache()**

Used to clear the 'frame cache'. This method is automatically called at the end of each frame.

*This method has no parameters*

Example usage
```
Cache.clearCache()
```

***

**clearPersistentCache()**

Used to clear the 'persistent cache'. This method is never called directly by Octopus, and the persistent cache will remain until manually cleared.

*This method has no parameters*

Example usage
```
Cache.clearPersistentCache()
```
