# SOLR SLAVES optimization
		--> reduce ramBufferSizeMB, maxBufferedDocs and mergeFactor in IndexerConfig to do frequent flush to disk to reduce heap memory usage
		--> in slaves memory should be dedicated to query/filter/docs cache rather than indexerconfig
		--> load index outside of heap using the JVM -XX:MaxDirectMemorySize
		--> minimum GC pause for better throughput
                --> both CMS and G1 works well if tuned properly.
		--> for facets, docValues can have a positive impact on both performance and memory usage for sorting
		--> check ETAG generation logic (SolrDispatchFilter --> doFilter --> HttpSolrCall --> call --> HttpCacheHeaderUtil --> doCacheHeaderValidation --> calcEtag --> calcEtag)
			--> Add CDN specific response headers for better browser/cdn caching
			--> Disable anykind of document update/Delete policy as it will change the index version of slaves and it will not be in sync with master
		--> review doc deletion policy in slave and repeater
		--> have bigger cache TTL in CDN configuration for better cache handling
                --> add all possible request query parameters for request caching in CDN
		--> increase polling interval gap to reduce the number of times slave replicates
		--> making solr index readonly after replication, disable all other autocommits apart from replication
		--> do request parameter validation, asking for millions of rows with e.g. rows=9999999 in combination with high query rate is a known combination that can also cause lots of full GC problems on moderate size indexes 		(https://github.com/cominvent/request-sanitizer-component)
                --> configure better stopwords
		
		Note: Since repeater will be configured with doc deletion policy, auto-commit will happen in repeater. 
		As such the master(searching) and master(replicable) will vary from time to time. 
		Salve(searching) must match master(replicable) and hence the deletion policy needs to be removed from slaves. (http://lucene.472066.n3.nabble.com/index-version-replicable-versus-searching-td4347421.html)
		<autoCommit> 
			<maxTime>${solr.autoCommit.maxTime:15000}</maxTime> 
			<openSearcher>false</openSearcher> 
		</autoCommit>
		<autoSoftCommit> 
			<maxTime>${solr.autoSoftCommit.maxTime:-1}</maxTime> 
		</autoSoftCommit> --> this is the reason for different master(searching) and master(replicable)
		
		CDN (https://community.akamai.com/thread/3164)
		====
		Akamai to origin - if there is a request to Akamai for a cacheable object, which is in fact in Akamai 
		cache and the (configured) TTL in Akamai cache has expired, then the Akamai server will make a conditional 
		GET request to the origin (condition for this to work: Last-Modified date is set by the origin). So the 
		origin may return a 304 if the object's Last-Modified date has not changed on the origin.
		
		Client to Edge - only if the client's browser issues a conditional GET request (which includes the Last-Modified timestamp) 
		then Akamai may return a 304 if the Last-Modified timestamp sent as part of the conditional GET request and the
		Last-Modified timestamp of the object in Akamai cache match. Please note that this depends a bit on the browser
		and whether the object is marked as cacheable by the browser.
 

Please note: TTL for caching on Akamai and at browser (downstream) may be differently set if provisioned accordingly on the Akamai configuration.

# Upgrade solr 5.x to solr to 6.X 
(review https://lucene.apache.org/solr/guide/6_6/major-changes-from-solr-5-to-solr-6.html):-
	--> for bug SOLR-8793
	--> for bug LUCENE-6970 
	--> recover from corrupt index
		--> java -cp .\lucene-core-4.3.0.jar org.apache.jar org.apache.lucene.index.CheckIndex lucene_indexdir -fix
	--> recover from index lock
		--> Unload and reload solr core (may solve lock issue)
		===========================
		curl "http://localhost:8983/solr/admin/cores?action=UNLOAD&core=talks"
		curl "http://localhost:8983/solr/admin/cores?action=CREATE&name=talks&instanceDir=installationDir>/bin/conf/cores/<collectionName>/""
			
# Use Optimization API rarely for larger indexes
(optimize master index after completing indexing and before replicating (optimize repeater and slave index once a day in off hours if possible)
	--> this will reduce the number of files(segment files) to be replicated
	--> expose solr optimization to scheduler

# JVM tuning :-
(considering not more than 2 cores and index size not more than 10 GB per core)
(MaxGCPauseMillis should be bigger for indexing master(1000) and smaller for slaves(100))
	-Xms512m -Xmx4096m -XX:+UseLargePages -XX:LargePageSizeInBytes=2m -XX:MaxDirectMemorySize=20480m -XX:+AggressiveOpts -XX:+UseFastAccessorMethods -XX:+UseBiasedLocking -XX:+UseCompressedOops -XX:+UseStringDeduplication -XX:+ParallelRefProcEnabled -XX:+PerfDisableSharedMem -XX:+HeapDumpOnOutOfMemoryError -XX:+PrintGCTimeStamps -XX:+PrintGCDateStamps -XX:+PrintGCDetails -XX:+PrintTenuringDistribution -XX:+PrintAdaptiveSizePolicy -XX:+PrintGCApplicationStoppedTime -XX:+PrintReferenceGC -Xloggc:../logs/solr_gc.log -XX:+UseG1GC -XX:MaxGCPauseMillis=1000 -XX:MaxHeapFreeRatio=45 -XX:InitiatingHeapOccupancyPercent=45

# Changes solrconfig.xml 
	## INDEXER optimization : 
		--> Use <directoryFactory name="DirectoryFactory" class="solr.MMapDirectoryFactory"/> with -XX:MaxDirectMemorySize=10240m and less -Xmx6144m (this will load index outside of heap)
		Check : -
                [itops@host-01 127 ~]$ ulimit -v
		unlimited
		[itops@host-01 0 ~]$ ulimit -m
		unlimited

		--> increase ramBufferSizeMB, maxBufferedDocs, maxMergedSegmentMB and mergeFactor to reduce disk IO and will hold more docs in memory after each commit rather than flushing to disk
		
	        Note : Sample indexing config, use the new TieredMergePolicy with settings for maxMergeAtOnce from 29-40 and segmentsPerTier from 39-40, and a maxMergedSegmentMB of 20,000 (20GB). Also vary the ramBufferSizeMB from 320-1526"
	        Use Native lock as OS will delete the write.lock if jvm crashes , which is an added advantage over simple locktype, info : maxMergedSegmentMB - default is 5GB	

# Review all fields definitions on solr.xml for all cores to reduce indexed/stored/duplicate#/unnecessary fields
	--> Remove duplicate fields like :-
	--> Revisit fields from their usability point of view.
	--> Does all these fields need to be indexed?
	--> use dynamic schema
        --> Set omitNorms/omitTf to false for fields which is not used for searching and hence doesn't require boosting


SOLR INFO
=========

index - > merge <- segements -> documents -> fields -> terms -> string
Field - normalization factor - score / hit on that field
		|- term vector - [text:term frequency]
		
term - [fieldname:value]
		|- stored(literal)/indexed(inverted)
		|- term dictionary - all terms / count of docs containing the term/ term frequency/ proximity data
		|- term frequency - count of docs containing the term/ frequency of term in a single doc if omitTf=false
		|- term proximity - position of the term in a doc

compound files - use when OS runs out of file handles

storedField should be marked as compressed fields too with enabling lazy field loading

reduce unnecessary indexed field

FastLRUCache - for query/fliter caching
filterCache - cache of unordered docs
documentCache-for stored fields
queryResultcache - cache for ordered docs
fieldValuecache - 

requestHandler --> preferLocalShards

Check cache metrics from solr admin UI

disable auto-optimization/programatic optimization

When indexing, memory usage will grow with the number of documents indexed until a commit is performed. 
A commit (including a soft commit) will free up almost all heap memory. 
To avoid very large heaps and associated garbage collection pauses during indexing, perform a manual (soft) commit periodically, or consider enabling autoCommit (or autoSoftCommit) in solrconfig.xml.



Wish list
=========
// TODO <optimization >
SEARCH optimization: 
Increase pageSize(test with 200, 500 and 1000) in delta-fetcher while fetching to reduce network calls
	--> this should decrease the overall amount of fetch
	--> low priority if kafka is used
Disable restapi in indexer master and repeater, if not used
	--> remove from pom.xml
	--> remove from solrconfig.xml for restapi request handler	
	
	

Check logic for FetchTimeWindowDurationMs
Check DocExpirationUpdateProcessorFactory in slaves for doc deletion policy tuning





# Notes:

### Deprecated SolrServer and subclasses have been removed, use SolrClient instead in 6.0.0
https://issues.apache.org/jira/browse/SOLR-8339

### Exceptions in solr 5.x : 
2018-03-06 08:55:06.985 +0000 ERROR  ERROR [o.a.s.u.CommitTracker                             ] <> [] auto commit error...:org.apache.lucene.index.CorruptIndexException: bits.deleted=29620 info.delcount=29622 (resource=BufferedChecksumIndexInput(MMapIndexInput(path="/opt/cms-discovery-restapi-app-server/bin/solrdata/aeg/index.20180301220100028/_57co_1ge.liv")))
        at org.apache.lucene.codecs.lucene50.Lucene50LiveDocsFormat.readLiveDocs(Lucene50LiveDocsFormat.java:94)
        at org.apache.lucene.index.SegmentReader.<init>(SegmentReader.java:73)
        at org.apache.lucene.index.ReadersAndUpdates.getReader(ReadersAndUpdates.java:145)
        at org.apache.lucene.index.BufferedUpdatesStream$SegmentState.<init>(BufferedUpdatesStream.java:384)
        at org.apache.lucene.index.BufferedUpdatesStream.openSegmentStates(BufferedUpdatesStream.java:416)
        at org.apache.lucene.index.BufferedUpdatesStream.applyDeletesAndUpdates(BufferedUpdatesStream.java:261)
        at org.apache.lucene.index.IndexWriter.applyAllDeletesAndUpdates(IndexWriter.java:3170)
        at org.apache.lucene.index.IndexWriter.maybeApplyDeletes(IndexWriter.java:3156)
        at org.apache.lucene.index.IndexWriter.prepareCommitInternal(IndexWriter.java:2823)
        at org.apache.lucene.index.IndexWriter.commitInternal(IndexWriter.java:2977)
        at org.apache.lucene.index.IndexWriter.commit(IndexWriter.java:2944)
        at org.apache.solr.update.DirectUpdateHandler2.commit(DirectUpdateHandler2.java:586)
        at org.apache.solr.update.CommitTracker.run(CommitTracker.java:216)
        at java.util.concurrent.Executors$RunnableAdapter.call(Executors.java:511)
        at java.util.concurrent.FutureTask.run(FutureTask.java:266)
        at java.util.concurrent.ScheduledThreadPoolExecutor$ScheduledFutureTask.access$201(ScheduledThreadPoolExecutor.java:180)
        at java.util.concurrent.ScheduledThreadPoolExecutor$ScheduledFutureTask.run(ScheduledThreadPoolExecutor.java:293)
        at java.util.concurrent.ThreadPoolExecutor.runWorker(ThreadPoolExecutor.java:1149)
        at java.util.concurrent.ThreadPoolExecutor$Worker.run(ThreadPoolExecutor.java:624)
        at java.lang.Thread.run(Thread.java:748)
        Suppressed: org.apache.lucene.index.CorruptIndexException: checksum passed (eba36aaf). possibly transient resource issue, or a Lucene or JVM bug (resource=BufferedChecksumIndexInput(MMapIndexInput(path="/opt/cms-discovery-restapi-app-server/bin/solrdata/aeg/index.20180301220100028/_57co_1ge.liv")))
                at org.apache.lucene.codecs.CodecUtil.checkFooter(CodecUtil.java:380)
                at org.apache.lucene.codecs.lucene50.Lucene50LiveDocsFormat.readLiveDocs(Lucene50LiveDocsFormat.java:101)
                ... 19 more


	
2018-03-06 08:55:00.069 +0000 INFO   INFO  [o.a.s.c.CachingDirectoryFactory                   ] <> [] Removing directory before core close: /opt/cms-discovery-restapi-app-server/bin/solrdata/aeg/in
dex.20180306085500021
2018-03-06 08:55:00.069 +0000 ERROR  ERROR [o.a.s.h.ReplicationHandler                        ] <> [] Index fetch failed :org.apache.solr.common.SolrException: Index fetch failed :
        at org.apache.solr.handler.IndexFetcher.fetchLatestIndex(IndexFetcher.java:515)
        at org.apache.solr.handler.IndexFetcher.fetchLatestIndex(IndexFetcher.java:254)
        at org.apache.solr.handler.ReplicationHandler.doFetch(ReplicationHandler.java:380)
        at org.apache.solr.handler.ReplicationHandler$2.run(ReplicationHandler.java:1037)
        at java.util.concurrent.Executors$RunnableAdapter.call(Executors.java:511)
        at java.util.concurrent.FutureTask.runAndReset(FutureTask.java:308)
        at java.util.concurrent.ScheduledThreadPoolExecutor$ScheduledFutureTask.access$301(ScheduledThreadPoolExecutor.java:180)
        at java.util.concurrent.ScheduledThreadPoolExecutor$ScheduledFutureTask.run(ScheduledThreadPoolExecutor.java:294)
        at java.util.concurrent.ThreadPoolExecutor.runWorker(ThreadPoolExecutor.java:1149)
        at java.util.concurrent.ThreadPoolExecutor$Worker.run(ThreadPoolExecutor.java:624)
        at java.lang.Thread.run(Thread.java:748)
Caused by: java.nio.file.NoSuchFileException: /opt/cms-discovery-restapi-app-server/bin/solrdata/aeg/index.20180301215600031/segments_925
        at sun.nio.fs.UnixException.translateToIOException(UnixException.java:86)
        at sun.nio.fs.UnixException.rethrowAsIOException(UnixException.java:102)
        at sun.nio.fs.UnixException.rethrowAsIOException(UnixException.java:107)
        at sun.nio.fs.UnixFileSystemProvider.newFileChannel(UnixFileSystemProvider.java:177)
        at java.nio.channels.FileChannel.open(FileChannel.java:287)
        at java.nio.channels.FileChannel.open(FileChannel.java:335)
        at org.apache.lucene.store.MMapDirectory.openInput(MMapDirectory.java:236)
        at org.apache.lucene.store.NRTCachingDirectory.openInput(NRTCachingDirectory.java:190)
        at org.apache.lucene.store.Directory.openChecksumInput(Directory.java:109)
        at org.apache.lucene.index.SegmentInfos.readCommit(SegmentInfos.java:294)
        at org.apache.solr.handler.IndexFetcher.fetchLatestIndex(IndexFetcher.java:371)
        ... 10 more

### CDN caching headers
Access-Control-Max-Age:<1 hour>
Cache-Control:max-age=30, public
Date:<current date>
ETag:"hash of current sorl slave index version"
Expires:<1 hour>
Last-Modified:<last time the solr index was opened for writing>

		
### Fix corrupted index
java -cp /usr/share/elasticsearch/lib/lucene-core-4.10.4.jar -ea:org.apache.lucene... org.apache.lucene.index.CheckIndex $datadir/nodes/0/indices/$index/$shard/index/
java -cp .\lucene-core-4.3.0.jar org.apache.jar org.apache.lucene.index.CheckIndex lucene_indexdir


