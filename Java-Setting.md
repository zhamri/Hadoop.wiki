```
% mate .zshrc

export JAVA_HOME=/Library/Java/JavaVirtualMachines/adoptopenjdk-8.jdk/Contents/Home

JAVA_HOME=$(/usr/libexec/java_home -v1.8)
export PATH=$PATH:$JAVA_HOME/bin

HADOOP_HOME="/Users/zhamri/Hadoop/hadoop-3.3.6"
export PATH=$PATH:$HADOOP_HOME/bin
export PATH=$PATH:$HADOOP_HOME/sbin

% source .zshrc
```

Check Version
```
% java -version
% echo $JAVA_HOME
% /usr/libexec/java_home
% /usr/libexec/java_home -v1.8
% where java
% which java
% jenv local 1.8


% hadoop version
% echo $HADOOP_HOME
% echo $HBASE_HOME 

% ssh localhost (make sure no password)
```