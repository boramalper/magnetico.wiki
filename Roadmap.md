# Roadmap

## for v0.1.1
### magneticod
* Fix issue #3.
* Re-evaluate the networking code to make it more predictable under lower bandwidth conditions. Precisely, I am afraid of a possible snowball effect in the v0.1.0. 

## for v0.2.0
### magneticod
* Add command-line interface for setting custom ports and addresses.

  **Considerations:**
  * For the UDP socket it's obviously needed, but do we also need this for temporary TCP sockets which connects to a remote peer?

* Consider porting to asyncio + [uvloop](https://github.com/magicstack/uvloop) and see if CPU usage decreases.
  
  **Considerations:**
  * Check if our primitive congestion control based on `PermissionError` will still work.

* Consider re-writing `bencode` module in Cython.

  **Considerations:**
  * Make sure this does NOT make installation more complicated than it is (longer times are okay, requiring gcc might be not; think twice).

### magneticow
* Create RSS files.

  **Thoughts:**
  * Feeds can be created when demanded first and stored at a temporary location for a pre-defined period of time (such as an hour) before being regenerated.
