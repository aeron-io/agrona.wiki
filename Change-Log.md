### 0.4.5 (14 Oct 2015)
* Performance improvements to FIFO structures
* Allow for better inlining of UnsafeBuffer bounds check.

### 0.4.4 (25 Sep 2015)
* Performance for iteration of hash maps.
* Reduced clustering in hash maps.
* Improved performance of bounds checks on UnsafeBuffer.
* Fix race conditions in rapidly cycling the lifecycle of AgentRunners in tests.
* Update to Grade 2.7.

### 0.4.3 (26 Aug 2015)
* Added ManyToManyConcurrentArrayQueue and ManyToOneConcurrentLinkedQueue.
* Off-heap buffer for storing records.
* Fix bug with primitive maps size method.
* Added NioSelectedKeySet.
