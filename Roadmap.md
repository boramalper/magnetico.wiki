# Roadmap

## for v0.2.1
### magneticod
* Fix issue #3.
* Re-evaluate the networking code to make it more predictable under lower bandwidth conditions.

## for v0.3.0
### magneticod
* Consider porting to asyncio + [uvloop](https://github.com/magicstack/uvloop) and see if CPU usage decreases.
  
  **Considerations:**
  * Check if our primitive congestion control based on `PermissionError` will still work.

### magneticow
* Make search faster!

  **Considerations:**
  * Consider [Whoosh](https://whoosh.readthedocs.io/en/latest/), stick to SQLite if in doubt.
    * We must also consider how to keep Whoosh index up to date as new torrents are being discovered.
    * Also, should we save the Whoosh index to disk or create it every single time **magneticow** starts. The latter
      gives us greater flexibility (at least until we reach v1.0.0) meanwhile it can cause really long startup times
      as well.

* Create RSS files.

  **Thoughts:**
  * Feeds can be created when demanded first and stored at a temporary location for a pre-defined period of time (such as an hour) before being regenerated.

## for v0.4.0
### magneticod
* Be a nice guy:
  * Implement [BEP 33](http://www.bittorrent.org/beps/bep_0033.html). See [issue #18](https://github.com/boramalper/magnetico/issues/18).
  * Implement [BEP 51](http://www.bittorrent.org/beps/bep_0051.html).
  * Although I doubt if any of these BEPs have widespread adoption so do **NOT** drop the support for the current
    method.


