# Redis, How is it faster?
- RAM-based
- Single-threaded read/write and IO multiplexing
- Redis leverages several efficient lower-level data structures.
They are often used as a cache, message broker, or streaming engine. Support for data structures, including basic data structures like String, List, Set, Hash, and SortedSet, and probabilistic data structures like Bloom Filter. The throughput can reach nearly 100k requests per second.

These data structures don’t need to go through the process of serialization and deserialization like normal on-disk data structures do, so can be optimized for fast reads and writes.