# Run the original MSocket Code

To run the original MSocket code and observer its latency. Follow these steps. This problem is not reproducible on a single machine so use two separate machines for running the server and client code.

1) Clone the git repo.
```
git clone https://github.com/zaf6862/msocket.git
```
2) Checkout the FixReadLatencyNoChanges branch
```
cd msocket
git checkout FixReadLatencyNoChanges 
```
3)Compile the code
```
ant jar
```
4) Run the code. On one machine run the server as follows
```
cd ReadLatencyScripts
javac -cp ../jars/msocket-1.0.0.jar:. MSocketServer.java
java -cp ../jars/msocket-1.0.0.jar:. MSocketServer [ServerIP]
```
On the other machine run the client as follows:
```
cd ReadLatencyScripts
javac -cp ../jars/msocket-1.0.0.jar:. MSocketClient.java
java -cp ../jars/msocket-1.0.0.jar:. MSocketClient [ServerIP] 0 1 
```

You should see the average and median transfer times on the client side and the read times are also logged on the client side. 

# Run the Optimized MSocket Code

The steps are almost the same as above for this except for one difference which is the specific branch we will be using. 

```
git clone https://github.com/zaf6862/msocket.git
cd msocket
git checkout zerobytecopy
ant jar
cd ReadLatencyScripts

#To run the server
javac -cp ../jars/msocket-1.0.0.jar:. MSocketServer.java
java -cp ../jars/msocket-1.0.0.jar:. MSocketServer [ServerIP]
 
#To run the client
javac -cp ../jars/msocket-1.0.0.jar:. MSocketClient.java
java -cp ../jars/msocket-1.0.0.jar:. MSocketClient [ServerIP] 0 1 
```

# Run the partially optimized MSocket code
The instructions for running this are also almost the same as above except for we use a different branch for this too.

```
git clone https://github.com/zaf6862/msocket.git
cd msocket
git checkout FixReadLatencyPartialChanges
ant jar
cd ReadLatencyScripts

#To run the server
javac -cp ../jars/msocket-1.0.0.jar:. MSocketServer.java
java -cp ../jars/msocket-1.0.0.jar:. MSocketServer [ServerIP]
 
#To run the client
javac -cp ../jars/msocket-1.0.0.jar:. MSocketClient.java
java -cp ../jars/msocket-1.0.0.jar:. MSocketClient [ServerIP] 0 1 
```

If you need to change the logging levels navigate to the file ReadLatencyScripts/logging.properties.