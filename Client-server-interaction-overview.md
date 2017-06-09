The Obsidian compiler builds for two different kinds of targets: client targets and server targets. Currently, the compiler only supports building for a locally-hosted server and a client that connects to an Obsidian server. The two machines can be anywhere as long as they can communicate via TCP/IP. In the future, we will support deploying on Hyperledger Fabric.

The Obsidian compiler takes a single .obs file as input. The file may contain any number of contracts. Exactly one of them must be a "main" contract. Each contract maps to a class; the main contract maps to a class that is considered the "main" class.

### Runtime library ###
Code that generates code is hard to write and hard to read. As a result, we avoid writing code-generation code for target code that does not depend on the input. Instead, there is runtime library code available (one set of classes for the server and one set for the client) that provides basic support for runtime operations. In the IntelliJ project, see the Obsidian Runtime directory. edu.cmu.cs.obsidian.chaincode.* classes pertain to the server; edu.cmu.cs.obsidian.client.* classes pertain to the client.

The word "mock" denotes code that pertains to locally-hosted servers (including client code to interface with them); these will eventually be replaced by non-mock code that communicates with Hyperledger. On the client side, the ChaincodeClientConnectionManager is responsible for all communications with the server.

### Serial execution ###
The server only accepts a connection from one client at a time, and that connection is maintained until the client has completed its transaction. Thus, if the client is invoking several transactions in sequence, no other transactions will be executed on the server in between.

### Server targets ###
When building for a server, the result is a jar file with one class per contract. Each class includes:
- One method per contract transaction
- Serialization and deserialization methods that can map an instance of the class to and from an array of bytes

In addition, the main class includes:
- a "main" method that:
 1. Invokes the generated class's constructor; reads current contract state from disk (if available).
 2. Opens a socket and listens for connections from clients (it eventually invokes `ChaincodeBaseMock.start()`, which repeatedly calls `handleRequest()`)
 3. Saves the current state to disk.
- A `run()` method, which is invoked by handleRequest() and dispatches each request to the appropriate transaction implementation

The server should be thought of as representing one instance of the contract. When the server is invoked, it should be given the path to a file where it can archive the state of the contract between runs. Again, when the contract is eventually deployed on Hyperledger, this server process infrastructure will be quite different.

### Client targets ###
A client contract must have a `main` transaction. For now, clients are restricted to getting access to all blockchain contracts through one specific remote contract. Thus, unlike the server's main transaction, the client's takes a reference to a remote contract instance. At runtime, the IP address of the server hosting this remote contract is passed as a command-line argument.

Also unlike server contracts (for now), clients can import other .obs files that contain contracts. The client contract should at least import the file containing the server contract. From the perspective of the client code, the interface is identical to the public interface of the server's contract. That is, all transactions can be invoked via the same syntax as if both contracts resided on the server. However, the implementation of the remote contract on the client is an RMI-style stub.

If the server reports that a transaction has failed, the stub will throw an exception. Currently, there is no way for the client to catch the exception, which means that the client's transaction will terminate. This may be revised in the future.

Stateful remote contracts are not yet supported. This should be fixed soon.