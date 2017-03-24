代码阅读笔记
=============
记录阅读代码的过程。
# 阅读README
首先在github上fork了rocksdb，在网页上查看了根目录下的几个md，了解rocksdb的基本信息。
# 浏览各子目录
使用vim浏览源代码根目录下的子目录
## arcanist_util
猜测是fb为rocksdb单独搞的一套代码风格检查小工具。
## build_tools
顾名思义build工具，一系列小脚本，包括以来检察、dockerbuild、并行编译、持续基础、回归测试等脚本。
## cmake
编译环境所需要的外部依赖的cmake脚本
## coverage
代码覆盖率

## db * TODO
正经代码

## docs
文档
## examples * TODO
使用rocksdb的样例代码
## hdfs
hdfs扩展，使得rocksdb可以在HDFS存储文件。

## include/rocksdb/ 对外暴露的headers
* c.h  C风格的类型定义和函数声明。大量的C风格函数，估计看完其他代码才能搞懂每部分函数的功能。。。
* cache.h  Cache的基类，支持LRUCache、ClockCache两种实现。
* compaction_filter.h  CompactionFilter功能是提供接口可在compaction过程中修改或删除key-value对。应用程序使用CompactionFilter定义对数据的调整，compaction过程可加载CompactionFilter，对每个key调用Filter方法。
* compaction_job_stats.h  compaction任务的统计数据。
* comparator.h  Slice比较函数，支持BytewiseComparator、ReverseBytewiseComparator
* convenience.h  DBOptions操作的辅助函数
* db.h DB的类定义, RocksDB的主要接口。
* db_dump_tool.h  DbDumpTool DB的dump工具。
* env.h  Env 系统环境句柄，包括文件管理、线程调度、日志等功能。
* experimental.h  性能测试、对比实验的代码。
* filter_policy.h  数据过滤策略，遍历数据时可通过FilterPolicy筛选自己需要的数据。
* flush_block_policy.h  确定何时将数据flush到硬盘。
* iostats_context.h  io性能数据上下文结构。
* iterator.h  Iterator 遍历keyvalue的迭代器接口。
* ldb_tool.h  辅助函数
* listener.h  EventListener 包含一系列回调函数，与RocksDB的动作相关联。这些回调函数不宜占用过多时间，因为会阻塞RocksDB的正常运转。
* memtablerep.h  MemTableRep MemTable数据结构 没看懂。。。
* merge_operator.h  MergeOperator merge操作
* metadata.h  元数据的数据结构，包括Column Family，Level，SstFile
* options.h  各种配置的数据结构。
* perf_context.h 用于性能指标统计的上下文结构。
* perf_level.h  性能统计辅助函数。
* persistent_cache.h  持久的缓存结构，用于缓存IO page。
* rate_limiter.h 磁盘写操作的限速器，主要针对Flush和Compaction动作限速。
* slice.h Slice 内存块封装类。将一块内存封装成一个Slice，方便函数间传递，本身不负责内存申请、释放。SliceParts 多个连续Slice对象组成的集合。
* slice_transform.h Slice转换器的纯虚类。 没搞懂使用场景...
* snapshot.h  处于特定状态的DB的句柄。Snapshot
* sst_dump_tool.h  啥都没有。
* sst_file_manager.h  SstFileManager  追踪SST文件、控制删除速率。
* sst_file_writer.h  SstFileWriter 创建Sst文件，这些文件后续会被添加到DB中。
* statistics.h  各种统计项定义。
* status.h  全局状态定义。
* table.h  TableReader,TableBuilder table相关数据结构。
* table_properties.h  table属性
* thread_status.h  线程状态定义
* threadpool.h  线程池接口
* transaction_log.h  没搞懂。。。
* types.h  SequenceNumber 即uint64_t
* universal_compaction.h  compaction配置类
* wal_filter.h  WAL日志的恢复过程(redo)。
* write_batch.h  批量写入操作，将一批写操作 原子地实施到DB。
* write_batch_base.h  批量写的基本操作接口。
* write_buffer_manager.h  WriteBufferManager Memtable固化后的缓冲区管理者。
* utilities/*  TODO... ...

## java
Rocksdb的java实现
## memtable (第一遍粗读)
内存型-数据结构，如跳表、哈希-链表、哈希-跳表等。
* hash_cuckoo_rep - 基于Cuckoo hashing实现的哈希表，实现MemTableRep接口, HashCuckooRepFactory::CreateMemTableRep方法创建HashCuckooRep；https://en.wikipedia.org/wiki/Cuckoo_hashing
* hash_linklist_rep - 使用SkipList作为长拉链、LinkList作为默认拉链的哈希表，实现MemTableRep接口，HashLinkListRepFactory::CreateMemTableRep方法创建HashLinkListRep
* hash_skiplist_rep - 使用SkipList作为拉链的哈希表实现实现MemTableRep接口，HashSkipListRepFactory::CreateMemTableRep方法创建HashSkipListRep
* skiplistrep - 使用InlineSkipList实现MemTableRep接口，SkipListFactory::CreateMemTableRep方法创建SkipListRep
* vectorrep - 使用stl::vector实现MemTableRep接口，VectorRepFactory::CreateMemTableRep方法创建VectorRep

## port * TODO
跨平台适配代码，使得db代码能够在win, *nix等平台正常编译、构建、运行。

## table * 存储层 table, block 的代码实现
* adaptive_table_factory.h,adaptive_table_factory.cc  AdaptiveTableFactory 自适应的table工厂。根据输入文件的Footer的数字生成对应的TableBuilder,TableReader。
* block.h,block.cc  Block类，描述数据在Block的组织形式和遍历、查找方法。这里的PrefixSeek很奇怪，效果和BinarySeek不同，但用在同一个场景中。感觉PrefixSeek没有被用到，也没有测过。。。我初步推断BlockIter::Seek在PrefixSeek的分支会有bug。
* block_prefix_index.h,block_prefix_index.cc  BlockPrefixIndex 为index block查询优化而设计的前缀索引。将所有restart point的key截断取前缀，形成<prefix, restart_idx_, num_restart_point_for_prefix>，进一步地构建成以prefix为key的拉链，即<prefix, List<restart_idx_>>。
* block_builder.h,block_builder.cc BlockBuilder 将依次传入的<key,value>按Block格式保存到Slice。
* filter_block.h  FilterBlockBuilder将Filter转为Slice, FilterBlockReader从SST中解析出filter
* table_builder.h  TableBuilder定义创建Table的接口，Table即不可变的有序key-value序列。
* table_reader.h  TableReader定义访问Table的接口。 每种类型的Table都需要实现TableBuilder,TableReader,TableFactory接口。
* bloom_block.h,bloom_block.cc  构建DynamicBloom然后将数据保存到Slice
* flush_block_policy.cc  FlushBlockBySizePolicy 根据累积的数据量确定是否将数据作为一个Block进行Flush的策略。
* format.h,format.cc  BlockHandle指向data block或meta block的指针, Footer 保存在每个table文件末尾的固定长度的信息（包含metaindex指针和index指针）。BlockContents 包含实际block数据的结构体。
* full_filter_block.h,full_filter_block.cc FilterBlockBuilder的一种实现，利用FilterBitsBuilder将key和prefix全部保存到Slice。FilterBlockReader的一种实现，从BlockContents中解析出Filter，利用FilterBitsReader判断key是否可能匹配。
* get_context.h,get_context.cc  GetContext 没搞懂，大概是数据访问过程中保存上下文的类。
* internal_iterator.h  InternalIterator table内部迭代器的接口定义。
* iterator_wrapper.h  对InternalIterator进行了封装，缓存了valid, key的结果，避免频繁的虚函数调用，性能更好？
* iterator.cc  定义特殊的迭代器，如Empty, Error。
* iter_heap.h  IteratorWrapper的最大/最小比较器。
* merging_iterator.h,merging_iterator.h  MergingIteratorBuilder, NewMergingIterator， 将多个迭代器组合在一起封装成一个迭代器对象，利用BinaryHeap使得新的迭代器遍历的key依然是有序的。
* meta_blocks.h,meta_blocks.cc  MetaIndexBuilder,PropertyBlockBuilder 利用BlockBuilder创建meta,property数据块。MetaIndexBlock的每条数据对应一个meta数据块的位置，PropertyBlock就是其中一种meta数据块。
* mock_table.h,mock_table.cc MockTable* 用于单元测试。
* persistent_cache_helper.h,persistent_cache_helper.cc  PersistentCacheHelper 将BlockContents和对应的CacheKey放入persistent_cache的辅助函数。没搞懂是用于什么场景？
* scoped_arena_iterator.h  ScopedArenaIterator InternalIterator的托管器，析构方法会调用InternalIterator的析构方法。
* sst_file_writer.cc  SstFileWriter的实现，将KeyValue数据写入sst文件。TODO 以后再细看
* sst_file_writer_collectors.h  SstFileWriterPropertiesCollector 收集保存SstFileWriter生成的table属性
* two_level_iterator.h,two_level_iterator.h  TwoLevelIterator 包含一个索引迭代器，指向一组有序的block，TwoLevelIterator将所有block的数据视为一个整体，按顺序依次访问KeyValue。
* block_based_table_factory.h,block_based_table_factory.cc  BlockBasedTableFactory用于创建BlockBasedTable{Builder,Reader}
* block_based_table_builder.h,block_based_table_builder.cc  BlockBasedTableBuilder用于把table的keyvalue数据保存到文件，包括IndexBuilder构建index block。
* block_based_table_reader.h,block_based_table_reader.cc  BlockBasedTable 大部分方法没看懂。。。

## third-party
第三方代码，辅助工具，如gtest, fbson。
## tools
辅助工具代码，如性能测试、dump测试、回归测试等
## util * TODO
辅助功能代码
* aligned_buffer.h - AlignedBuffer管理一块对齐的内存buffer，主要用于direct I/O。
* allocator.h - Allocator内存分配器的接口定义。
* arena.h,arena.cc - Arena实现了内存分配器接口Allocator。是个简单的内存分配器，支持huge page，不支持内存回收，仅当分配器析构时释放其管理的内存块。
* autovector.h - autovector 模仿stl::vector的高效数据结构，禁用了部分stl::vector的特性。其利用预分配的栈内存作为vector，对小数组可以达到更好的性能。其实就是把局部作用于的 char x[Size]; 包装成vector来用，性能更好。
* bloom.cc - FullFilterBitsBuilder根据输入的一组key构造一个filter；FullFilterBitsReader使用filter查询key是否命中；BloomFilterPolicy实现了另一个filter，同时对外提供了FullFilter的Builder,Reader的接口。感觉这段代码有点丑啊...
* cf_options.h,cf_options.cc - ImmutableCFOptions定义了不可变的配置项；MutableCFOptions可变配置项
* channel.h - channel 一个线程安全的队列std::Queue<T> ...
* clock_cache.h,clock_cache.cc - ClockCache, NewClockCache CLOCK算法的一种Cache实现，在并发性能上比LRUCache更具优势。 TODO：并发设计需要继续学习，并考虑是否可以去掉全局mutex？
* coding.h,coding.cc uint32,uint64的Varint编码解码函数，目的是小整数压缩节省空间。
* compaction_job_stats_impl.cc
* comparator.cc
* compression.h 一些第三方压缩函数的接口封装。
* concurrent_arena.h,concurrent_arena.cc  ConcurrentArena适用于多线程环境下的并发内存管理器，对Arena进行了补充，为每个线程预留了小块内存池，提升小内存申请速度。
* crc32c.h,crc32c.cc  Extend计算一段数据的CRC32校验码。
* db_options.h,db_options.cc  ImmutableDBOptions,MutableDBOptions 配置项
* delete_scheduler.h,delete_scheduler.cc 文件删除控制器，将文件移动到垃圾目录并控制文件删除的速度，短时间内大量删除文件导致系统性能不稳定。
* dynamic_bloom.h,dynamic_bloom.cc  DynamicBloom 动态BloomFilter，随时添加key。
* env.cc,
* env_chroot.h,env_chroot.cc  NewChrootEnv ?
* env_hdfs.cc  NewHdfsEnv,HdfsEnv的实现：hdfs 文件接口的封装。
* env_posix.cc  PosixEnv的实现： posix 文件接口、线程接口的封装。
* event_logger.h,event_logger.cc  事件日志记录器EventLogger。
* fault_injection_test_env.h,fault_injection_test_env.cc  
* file_reader_writer.h,file_reader_writer.cc  FileReader,FileWriter抽象层的文件读写逻辑，不关心底层系统类型。
* file_util.h,file_util.cc  文件复制、删除等操作。
* filter_policy.cc 
* hash.h,hash.cc  Hash, BloomHash, GetSliceHash, SliceHasher
* hash_map.h  HashMap 功能与std::unordered_map相似，实现中避免频繁地内存的申请、释放。内部是一个std::array<autovector<std::pair, 1>, bucketsize>的结构。
* heap.h  BinaryHeap 为多路归并排序优化的heap。pop操作效率更高，提供了replace_top方法比std的pop+push更好。这个heap用在RocksDB的L0层数据compaction，每个L0层文件包含的key都是顺序上非常相近的。
* histogram.h,histogram.cc Histogram 动态柱状统计，对整数按基数进行分桶计数，支持平均值、标准差、百分位数等统计函数。
* histogram_windowing.h,histogram_windowing.cc  HistogramWindowingImpl 按固定的时间窗口进行动态分桶统计
* instrumented_mutex.h,instrumented_mutex.cc  InstrumentedMutexLock 对port::Mutex的封装，提供了计时统计功能，通过析构方法执行unlock。instrumented是什么鬼？
* io_posix.h,io_posix.cc  SequentialFile,RandomAccessFile,WritableFile接口的posix实现，支持directio,mmap等方式。
* iostats_context_imp.h,iostats_context.cc  IOStatsContext的部分函数实现，没看懂是什么用途。。
* kv_map.h  KVMap 即std::map<string, string, BytewiseComparator>  BytewiseComparator按字节序比较大小。
* log_buffer.h,log_buffer.cc  LogBuffer 日志缓存器，支持将缓存的日志批量写入Logger。
* logging.h,logging.cc 日志打印时需要的一些字符串格式转换函数。
* lru_cache.h,lru_cache.cc  LRUCache LRU算法实现，支持高低两个级别。
* memenv.cc  MemEnv 将内存封装成文件读写接口。
* memory_usage.h  近似计算std::unordered_map的内存使用量。
* mock_env.h,mock_env.cc  MockEnv ?
* murmurhash.h,murmurhash.cc murmur_hash google提出的一种hash算法
* mutexlock.h  MutexLock、ReadLock、ReadUnlock、WriteLock 辅助类，封装系统mutex,rwlock，构造方法加锁、析构方法释放锁；SpinLock 使用原子操作实现自旋锁，在低竞争的场景下性能非常好。
* options.cc,options_helper.cc,options_helper.h,options_parser.cc,options_parser.h,options_sanity_check.cc,options_sanity_check.h
* perf_context_imp.h,perf_context.cc,perf_level_imp.h,perf_level.cc
* perf_step_timer.h  PerfStepTimer用于性能测试的计时器。
* posix_logger.h  PosixLogger 使用posix文件接口的日志。
* random.h,random.cc  Random,Random64 简单的伪随机数生成器
* rate_limiter.h,rate_limiter.cc  GenericRateLimiter 支持高低优先级的流量限速器
* sharded_cache.h,sharded_cache.cc  ShardedCache基类，分片式缓存，将key哈希到一个Shard后进行读写查，避免单Cache的多线程竞争。
* slice.cc  Slice、SliceTransform类实现以及相关辅助函数。
* sst_file_manager_impl.h,sst_file_manager_impl.cc SstFileManagerImpl 追踪SST文件、控制删除速率。
* statistics.h,statistics.cc  各种计时器耗时的柱状统计类，没看懂做什么...
* status.cc,status_message.cc  全局状态定义。
* stderr_logger.h  StderrLogger stderr的日志类。
* stop_watch.h  StopWatch,StopWatchNano 计时器类，将耗时存入参数中。
* string_util.h,string_util.cc  StringSplit字符串切分；ToString将非字符串类型转为std::string。
* sync_point.h,sync_point.cc  SyncPoint 复现线程竞争的辅助类。在DEBUG模式下， 开发者利用TEST_SYNC_POINT(x)指定同步点，同步点即线程执行流中的一个代码位置。单元测试时，同步点之间的执行顺序可以被追踪，复现一个期望的线程竞争场景。
* testharness.h,testharness.cc  单元测试辅助函数
* testutil.h,testutil.cc  单元测试辅助代码。
* thread_local.h,thread_local.cc  ThreadLocalPtr 线程本地存储。利用__thread为每个线程维护一个独立的ThreadData。
* thread_operation.h  线程状态定义
* thread_status_impl.cc 线程状态辅助函数
* thread_status_updater.h,thread_status_updater.cc  线程状态更新，没搞懂这套thread代码的目的。。。
* thread_status_util.h,thread_status_util.cc  更新thread-local的线程状态。
* threadpool_imp.h,threadpool_imp.cc  一个ThreadPool，使用ThreadStatusUtil维护线程状态。
* xfunc.h,xfunc.cc  单元测试辅助代码
* xxhash.h,xxhash.cc  速度极快的哈希算法，速度是其他常用哈希算法的几倍(MD5的16倍)，而且哈希效果非常好、与MD5,SHA1,MumurHash相当。代码确实简单性能高，但没看出来为什么效果好。大概做法是每4个字节和素数相乘，结果做bitwise翻转，再乘素数，每隔16字节对位求和后翻转再求和，最后进行移位、异或、乘素数等计算，不需要查表附加空间非常少，所以性能很好。

## utilities * TODO
Rocksdb的各种附加功能特性，没有细看。。。