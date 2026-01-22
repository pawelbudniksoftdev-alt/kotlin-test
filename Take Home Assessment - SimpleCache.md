## Code Review

You are reviewing the following code submitted as part of a task to implement an item cache in a highly concurrent application. The anticipated load includes: thousands of reads per second, hundreds of writes per second, tens of concurrent threads.
Your objective is to identify and explain the issues in the implementation that must be addressed before deploying the code to production. Please provide a clear explanation of each issue and its potential impact on production behaviour.

```kotlin
import java.util.concurrent.ConcurrentHashMap

class SimpleCache<K, V> {
    private val cache = ConcurrentHashMap<K, CacheEntry<V>>()
    private val ttlMs = 60000 // 1 minute

    data class CacheEntry<V>(val value: V, val timestamp: Long)

    fun put(key: K, value: V) {
        cache[key] = CacheEntry(value, System.currentTimeMillis())
    }

    fun get(key: K): V? {
        val entry = cache[key]
        if (entry != null) {
            if (System.currentTimeMillis() - entry.timestamp < ttlMs) {
                return entry.value
            }
        }
        return null
    }

    fun size(): Int {
        return cache.size
    }
}
```

---

---

I think there are main 3 issues.

1. Expired data is never removed (fun get()...)

Problem:
When data becomes old, it stays in the cache forever and keeps using memory, so memory keeps growing and the app can slow down or crash.

How to fix:
Remove expired entries when reading them or run a background cleanup task that deletes old data.

```
fun get(key: K): V? {
    val entry = cache[key]
    if (entry != null) {
        if (System.currentTimeMillis() - entry.timestamp < ttlMs) {
            return entry.value
        }
    //// --- FIXING PART --- ////
        else {
            cache.remove(key)
        }
    }
    return null
}
```

2. No limit on cache size

Problem:
The cache can grow endlessly because there is no maximum size, so high traffic can use too much memory and cause instability.

How to fix:
Add a maximum size and an eviction policy (for example, remove least-used items).

```
class SimpleCache<K, V> {
    private val maxSize = 10000
    private val cache = ConcurrentHashMap<K, CacheEntry<V>>()
    ...
    private fun evictOldest() {
        val oldest = cache.entries.minByOrNull { it.value.timestamp }
        if (oldest != null) {
            cache.remove(oldest.key)
        }
    }

    fun put(key: K, value: V) {
        if (cache.size >= maxSize) {
            evictOldest()
        }
        cache[key] = CacheEntry(value, System.currentTimeMillis())
    }
    ...
}
```

3. Time handling is unsafe

Problem:
The code uses system time, which can suddenly change (for example due to clock sync), so items may expire too early or too late, causing incorrect behaviour.

How to fix:
Use a monotonic clock (like System.nanoTime()) or an injected clock for time tracking.

It's the fixed final code.

```
import java.util.concurrent.ConcurrentHashMap
import java.util.concurrent.TimeUnit

class SimpleCache<K, V> {
    private val cache = ConcurrentHashMap<K, CacheEntry<V>>()
    private val ttlNs = private val ttlNs = TimeUnit.MILLISECONDS.toNanos(60000)

    data class CacheEntry<V>(val value: V, val timestampNs: Long)

    private fun evictOldest() {
        val oldest = cache.entries.minByOrNull { it.value.timestampNs }
        if (oldest != null) {
            cache.remove(oldest.key)
        }
    }

    fun put(key: K, value: V) {
        if (cache.size >= maxSize) {
            evictOldest()
        }
        cache[key] = CacheEntry(value, System.nanoTime())
    }

    fun get(key: K): V? {
        val entry = cache[key] ?: return null
        val now = System.nanoTime()

        return if (now - entry.timestampNs < ttlNs) {
            entry.value
        } else {
            cache.remove(key, entry)
            null
        }
    }

    fun size(): Int {
        return cache.size
    }
}

```
