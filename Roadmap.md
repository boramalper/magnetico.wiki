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
* Create RSS files.

  **Thoughts:**
  * Feeds can be created when demanded first and stored at a temporary location for a pre-defined period of time (such as an hour) before being regenerated.
