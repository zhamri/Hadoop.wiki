
When you start a Hadoop cluster using commands like __start-dfs.sh__ and __start-yarn.sh__, several Java processes are initiated to run the different components of Hadoop. You can list these processes using the __jps__ command. Here are the key Java processes you should typically see for a fully operational Hadoop environment:

1. __NameNode__: This is the master node of the Hadoop Distributed File System (HDFS). It manages the metadata of the HDFS. If you're running a fully distributed setup, this will be on a dedicated master machine.

1. __DataNode__: These nodes store the actual data in HDFS. In a fully distributed setup, each machine acting as a DataNode will run this process.

1. __SecondaryNameNode__: This process performs housekeeping functions for the NameNode, like periodic merging of namespace image with edit logs. It's a common misconception that this is a backup NameNode, but it's not.

1. __ResourceManager (part of YARN)__: This process manages the allocation of compute resources in the cluster. In a full-fledged cluster, it typically runs on a separate machine.

1. __NodeManager (part of YARN)__: Each NodeManager takes care of the containers and resource usage on its machine. If you're running a YARN cluster, each DataNode will typically also run a NodeManager.

1. __JobHistoryServer (optional)__: This process stores information about completed jobs and is part of YARN.

Depending on the configuration and the version of Hadoop, there may be additional or fewer services. For example, in a simple pseudo-distributed setup (where Hadoop is configured to run on a single machine in a distributed manner), all these processes will be running on your local machine.

In a more complex, fully distributed setup, these processes would be distributed across multiple machines. Additionally, if you're running other Hadoop ecosystem components (like HBase, Hive, etc.), there would be additional processes for those as well.