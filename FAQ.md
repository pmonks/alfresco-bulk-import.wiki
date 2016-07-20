
Table of Contents
=================

* [Q\. I gave the Alfresco process a bunch more memory / CPU, but my import didn't speed up\.  Shouldn't it have gotten a lot faster?](#q-i-gave-the-alfresco-process-a-bunch-more-memory--cpu-but-my-import-didnt-speed-up--shouldnt-it-have-gotten-a-lot-faster)
* [Q\. Can I run imports on more than one server in an Alfresco cluster?](#q-can-i-run-imports-on-more-than-one-server-in-an-alfresco-cluster)
* [Related Q\. I tried to run the Bulk Import Tool on multiple cluster nodes and got a JobLockService exception\.](#related-q-i-tried-to-run-the-bulk-import-tool-on-multiple-cluster-nodes-and-got-a-joblockservice-exception)
* [Q\. Why are the instantaneous rates on the graphs so bursty?](#q-why-are-the-instantaneous-rates-on-the-graphs-so-bursty)
* [Q\. After a little while I'm seeing long periods of zero instantaneous activity, followed by a solitary large burst\.  What's going on?](#q-after-a-little-while-im-seeing-long-periods-of-zero-instantaneous-activity-followed-by-a-solitary-large-burst--whats-going-on)
* [Q\. At the start of an import, I see a high "nodes imported per second" reading, but "bytes imported per second" is stuck on zero\.  What's happening?](#q-at-the-start-of-an-import-i-see-a-high-nodes-imported-per-second-reading-but-bytes-imported-per-second-is-stuck-on-zero--whats-happening)
* [Q\. At the start of an import, I see "Threads: 0 active of 0 total", but the import seems to be progressing\.  Why is this?](#q-at-the-start-of-an-import-i-see-threads-0-active-of-0-total-but-the-import-seems-to-be-progressing--why-is-this)
* [Q\. What does batch "weight" mean?](#q-what-does-batch-weight-mean)
* [Q\. Why is the count of "folders scanned" so much higher than the actual number of folders on disk in the source content set?](#q-why-is-the-count-of-folders-scanned-so-much-higher-than-the-actual-number-of-folders-on-disk-in-the-source-content-set)
* [Q\. What are these 2016\-01\-01 00:00:00,000 WARN [org\.alfresco\.repo\.cache\.TransactionalCache\.org\.alfresco\.cache\.node\.aspectsTransactionalCache] [http\-bio\-8080\-exec\-13] Transactional update cache 'org\.alfresco\.cache\.node\.aspectsTransactionalCache' is full (65000)\. warnings in the log?  Should I be concerned??](#q-what-are-these-2016-01-01-000000000-warn-orgalfrescorepocachetransactionalcacheorgalfrescocachenodeaspectstransactionalcache-http-bio-8080-exec-13-transactional-update-cache-orgalfrescocachenodeaspectstransactionalcache-is-full-65000-warnings-in-the-log--should-i-be-concerned)
* [Q\. Why does VersionEye says the tool's dependencies are insecure (![Dependency Status](https://www.versioneye.com/user/projects/577fc7185bb1390040177bff/badge.svg?style=flat-square))?](#q-why-does-versioneye-says-the-tools-dependencies-are-insecure-)

----

### Q. I gave the Alfresco process a bunch more memory / CPU, but my import didn't speed up.  Shouldn't it have gotten a lot faster?

**A.** No.  Bulk imports are usually I/O bound, so adding more CPU or memory capacity when neither is the bottleneck isn't going to help much, if at all.  Instead I'd focus on the classical performance tuning process:

1. Identify the performance objective (so you know when to stop)
2. Measure the system
3. Identify the bottleneck
4. Fix the bottleneck
5. Measure the system again.  If the performance objective isn't met, go to step 3.
6. ???
7. PROFIT!!!1

Step #1 is critically important, otherwise this process becomes an infinite loop!

----

### Q. Can I run imports on more than one server in an Alfresco cluster?

**A.** Yes, though it may not accomplish much if your bottleneck is in a shared component (database, contentstore, network, source filesystem - see previous question).

### Related Q. I tried to run the Bulk Import Tool on multiple cluster nodes and got a JobLockService exception.

**A.** You're using the embedded fork, which is a cluster-singleton process.  One of numerous reasons to avoid the embedded fork.

----

### Q. Why are the instantaneous rates on the graphs so bursty?

**A.** To avoid double counting (e.g. during a transactional retry), the tool only "counts" the target data when a transaction is committed.  This makes the various target counters appear to be a lot more bursty than they actually are.  The best solution is to focus on the moving average, since it's a better indicator of overall throughput.

----

### Q. After a little while I'm seeing long periods of zero instantaneous activity, followed by a solitary large burst.  What's going on?

**A.** This is partly related to the previous question, and is something I've observed in my test environment too.  While I'm not 100% sure I know the answer, what I think is happening is that transaction commits across the various worker threads end up falling into alignment.  Initially I figured it was just because I was starting all of the worker threads at the same time, but after adding in [staggered startup logic](https://github.com/pmonks/alfresco-bulk-import/blob/2.0-RC1/amp/src/main/java/org/alfresco/extension/bulkimport/impl/BulkImportThreadFactory.java#L53) what I saw was that the "coherence pattern" would eventually re-emerge anyway.  It's possible this is specific to the database I'm testing on (MySQL 5.6.25) but regardless, I'd be very keen to hear from a database expert who might be able to explain the observed behaviour in more detail.

----

### Q. At the start of an import, I see a high "nodes imported per second" reading, but "bytes imported per second" is stuck on zero.  What's happening?

**A.** The tool imports the entire directory structure first, before importing any files.  Directories count as nodes in the repository, but are (obviously) empty - they contain no data.

----

### Q. At the start of an import, I see "Threads: 0 active of 0 total", but the import seems to be progressing.  Why is this?

**A.** The tool imports the directory structure and the first couple of batches of content on a single thread, since:

1. directories are "dependent" on each (they can be nested), so it's not possible to reliably import the structure in a multi-threaded way - multi-threaded imports don't guarantee ordering, meaning it would be  possible for a child folder to be imported before its parent has been imported (which will fail for obvious reasons)

2. for small imports the cost of spinning up the multi-threaded import machinery outweighs the benefits, so the first couple of batches (couple of hundred files) are imported serially, and only once a certain threshold is reached (currently 3 batches, but this is an internal implementation detail that may change) does multi-threading kick in

During this single-threaded phase the worker threads haven't been created yet, and so the tool reports that zero threads are active (it's reporting on the size of the worker thread pool).  Arguably it should report that 1 thread is active, even though that thread is not part of the worker thread pool - feel free to [raise an issue](https://github.com/pmonks/alfresco-bulk-import/issues/new) if you think this is problematic.

----

### Q. What does batch "weight" mean?

**A.** Nothing.  "Weight" is a unitless value that's simply used for comparing the approximate size of each imported node while constructing batches.  It's intended to be proportional to the amount of work the database will have to do while importing that node, but the value itself is meaningless (it's not "number of nodes" or "number of database rows" or anything like that - it's simply a unitless value).

----

### Q. Why is the count of "folders scanned" so much higher than the actual number of folders on disk in the source content set?

**A.** The "Default" source (which imports from a filesystem) scans the source content set twice:

1. to enumerate all of the folders in the source content set and submit them for import
2. to enumerate all of the files in the source content set and submit them for import

While this may seem inefficient, it is preferable than scanning once and holding the entire set of filenames in memory - the memory usage with that approach would be O(N) on the number of folders + files in the source content set, and could easily exceed the total heap available to the tool in the presence of large (multi-million node) source content sets.  In addition, on modern platforms, performing a recursive folder listing is reasonably fast - no file data is being read, just the index entries in the filesystem (inodes in Unixland), and most operating systems have caches for these data structures.

Some quick math, because I was intrigued.  On the JVM on my Mac (`java version "1.8.0_92" Java(TM) SE Runtime Environment (build 1.8.0_92-b14) Java HotSpot(TM) 64-Bit Server VM (build 25.92-b14, mixed mode)`) a `java.io.File` object has a fixed overhead of approximately 70 bytes, and consumes a byte for every character in the fully qualified path of that file (it's probably more than that if the path contains Unicode characters).  If we assume the average fully qualified path length is around 50 characters, that means each `java.io.File` object will consume, on average, 120 bytes.  If we naively assume that the tool can consume 100MB of the Alfresco heap without causing instability in the system, that means we can store `104,857,600 ÷ 120`, or approximately 870,000 File objects before we start running into trouble.

870,000 source files is not especially large for an import, especially ones that contain shadow metadata and version files (which each count towards the File total, but don't count towards the imported node count).  Given that the tool is regularly used for imports containing millions to tens-of-millions of imported nodes (which translates to an even higher number of source files on-disk), it's clear that caching these file entries simply to save ourselves a second scan of the source content set isn't justifiable.

----

### Q. What are these `2016-01-01 00:00:00,000 WARN [org.alfresco.repo.cache.TransactionalCache.org.alfresco.cache.node.aspectsTransactionalCache] [http-bio-8080-exec-13] Transactional update cache 'org.alfresco.cache.node.aspectsTransactionalCache' is full (65000).` warnings in the log?  Should I be concerned??

**A.** Generally these can be ignored without serious consequences - they're an indication that one of Alfresco's caches is full and has had to be flushed.  While there are performance impacts when this happens, your import should continue to function correctly (albeit more slowly than might otherwise happen).  That said you may wish to allocate more RAM to the Alfresco JVM (if possible) so that these caches can be sized larger.

There's [a good blog post](https://www.alfresco.com/blogs/lcabaceira/2014/05/29/repository-caches/) that goes into more detail on this, and other, Alfresco caching issues.

----

### Q. Why does VersionEye says the tool's dependencies are insecure ([![Dependency Status](https://www.versioneye.com/user/projects/577fc7185bb1390040177bff/badge.svg?style=flat-square)](https://www.versioneye.com/user/projects/577fc7185bb1390040177bff?child=summary#tab-dependencies))?

**A.** The bulk import tool has no direct dependencies, beyond the core Alfresco Java APIs (as provided by the [Alfresco SDK](https://artifacts.alfresco.com/nexus/content/repositories/alfresco-docs/alfresco-sdk-aggregator/latest/index.html)).  However by default VersionEye evaluates the security of all _transitive_ dependencies, which includes all of Alfresco's own dependencies, some of which are indeed insecure.  If this is of concern, I'd suggest creating a [JIRA](http://issues.alfresco.com/) and/or [support request](http://support.alfresco.com/) directly with Alfresco.

VersionEye also provides a configuration option for turning off transitive validation of dependencies, but I would prefer not to do that as it masks the problem without addressing it.

----
Back to [wiki home](https://github.com/pmonks/alfresco-bulk-import/wiki/Home).