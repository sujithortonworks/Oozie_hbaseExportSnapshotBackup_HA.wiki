* Creates hbase-site.xml from passed env variables for source and destination clusters under new folders "src" and "dest" respectively
* Connects to Source Cluster using hbase shell as follows and removes existing snapshot and takes a new snapshot (srcSnapshotName) for provided srcTableName with hbase shell 
`hbase --config src shell -n`
* Exports snapshot to destination cluster using hbase exportsnapshot tool in general follows:
```
export HADOOP_CLASSPATH=`hbase classpath`
hadoop jar /usr/hdp/current/hbase-client/lib/hbase-server.jar exportsnapshot \
-snapshot ${srcSnapshotName} \
-copy-to hdfs://${dest_dfs_internal_nameservices}${destHbaseRootDir} "
```
the exact command is as follows:
```
hadoop jar /usr/hdp/current/hbase-client/lib/hbase-server.jar exportsnapshot \
-Ddfs.nameservices=${dfs_internal_nameservices} \
-Ddfs.client.failover.proxy.provider.${dest_dfs_internal_nameservices}=org.apache.hadoop.hdfs.server.namenode.ha.ConfiguredFailoverProxyProvider \
-Ddfs.ha.namenodes.${dest_dfs_internal_nameservices}=nn1,nn2 \
-Ddfs.namenode.rpc-address.${dest_dfs_internal_nameservices}.nn1=${dest_dfs_namenode_rpc_address_nn1} \
-Ddfs.namenode.rpc-address.${dest_dfs_internal_nameservices}.nn2=${dest_dfs_namenode_rpc_address_nn2} -Dmapreduce.job.send-token-conf='mapreduce.jobhistory.principal|^dfs.nameservices|^dfs.namenode.rpc-address.*|^dfs.ha.namenodes.*|^dfs.client.failover.proxy.provider.*|dfs.namenode.kerberos.principal' -snapshot ${srcSnapshotName} -copy-to hdfs://${dest_dfs_internal_nameservices}${destHbaseRootDir} 
```
* Connects to remote cluster using hbase shell with dest config and removes existing Table and clones a new table (destTableName) for provided destSnapshotName with hbase shell 
