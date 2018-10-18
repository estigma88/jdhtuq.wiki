jDHTUQ is a peer-to-peer DHT system based on Chord algorithm, but built to generalize the implementation of peer-to-peer DHT systems. It have two fundamental services, put and get of a resource.

**jDHTUQ is using:**

- Reusable api for lookup and storage
- One implementation of Chord algorithm
- One implementation of a resources management (DHash)
- Spring Boot Starters for easy setup
- Independent communication module configurable
- Peer to peer communication simulation using a data structure
- Peer to peer network communication using sockets

This project is conformed by a communication module, storage services api, lookup services api and two implementations, Chord like lookup service and DHash like storage service.

The communication module is designed to be customizable and reusable. It have two general implementations, communication on a data structure (exist graphics user interface where you see how the algorithm lookup and transfers) and on a network.

Storage services api and lookup services api defines all services necessary for implementation of resources management and overlays network (like Chord, Kademlia, Pastry, Biseroy, etc).

Chord layer is an implementation of overlay network and exposes all services from lookup services api. DHash layer is an implementation of resources management and exposes all services from storage services api. This is made to be loosely coupled. For example, it is possible to implement any overlay network that implements the lookup services api and use the same layer of
resources management.

# Index
1. [Download jDHTUQ](#download-jdhtuq)
1. [Running jDHTUQ](#running-jdhtuq)
1. [Peer to peer simulation interface](#peer-to-peer-simulation-interface)
   1. [Routing and storage](#routing-and-storage)
   1. [Specifing length key](#specifing-length-key)
   1. [Creating nodes](#creating-nodes)
   1. [Deleting nodes](#deleting-nodes)
   1. [Putting resources](#putting-resources)
   1. [Getting resources](#getting-resources)
   1. [Hashing utilities](#hashing-utilities)
1. [Peer to peer standalone network interface](#peer-to-peer-standalone-network-interface)
1. [Peer to peer standalone network](#peer-to-peer-standalone-network)
1. [Using layers as dependencies](#using-layers-as-dependencies)
1. [Integration tests](#integration-tests)
   1. [Integration tests for data structure peer to peer simulation](#integration-tests-for-data-structure-peer-to-peer-simulation)
   1. [Integration tests for socket - network peer to peer simulation](#integration-tests-for-socket---network-peer-to-peer-simulation)
   
## Download jDHTUQ
[![Github Releases (by Asset)](https://img.shields.io/github/downloads/estigma88/jdhtuq/desktop-structure-gui-v2.0.4/desktop-structure-gui-2.0.4.jar.svg)](https://github.com/estigma88/jdhtuq/releases/download/desktop-structure-gui-v2.0.4/desktop-structure-gui-2.0.4.jar)     [![Github Releases (by Asset)](https://img.shields.io/github/downloads/estigma88/jdhtuq/desktop-network-gui-v2.0.6/desktop-network-gui-2.0.6.jar.svg)](https://github.com/estigma88/jdhtuq/releases/download/desktop-network-gui-v2.0.6/desktop-network-gui-2.0.6.jar)     [![Github Releases (by Asset)](https://img.shields.io/github/downloads/estigma88/jdhtuq/standalone-network-v2.0.6/standalone-network-2.0.6.jar.svg)](https://github.com/estigma88/jdhtuq/releases/download/standalone-network-v2.0.6/standalone-network-2.0.6.jar)

## Running jDHTUQ
You can download any of the versions and run with a double click or with `java -jar` command
The node created will save the resouces in the build/dhash path.

## Peer to peer simulation interface
The data structure GUI is composed by two main components, routing and storage, and hashing utilities.

### Routing and storage
![](imgs/20180415-164058.png)

### Specifing length key
The length key is the hashing length in BITS. Represents the size of fingers table (for lookup service Chord) and therefore impact of stabilization time of network.

To configure the length key, use the spinner in Hashing Configurations(brown color).

**Note: **For hashing we use SHA-1. If length key is lower than 160 bits, THERE IS NOT guaranteed that all hashings generated will be unique.

### Creating nodes
There are three ways to create nodes: **Create Node**, **Create N Nodes** and **Create F Nodes**. This operations are in Nodes Manager (green color).

**Create Node** creates a node with the specified name. If there is not name specified, the node name is generated automatically lik an incremental numbere. If you want, you can simulate the behavior in the peer to peer network communicacion using as name the internet address.

**Create N Node** creates a determinate nodes number. Must set a number greater that 0.

**Create F Node** creates a determinate number of nodes based on a text file with nodes names separated by ENTER.

All nodes created are shown like list in Nodes Manager (green color) linking node hashing and name, also it is showing in Ring Panel (blue color) like a point in circle with node number . The list is ordered by hashing.

![](imgs/20180415-165048.png)

You can select any node in Ring Panel (blue color) or in Nodes Manager
(green color). In Hashing Configurations (brown color) shows the
hashing (green color) of selected node. You can configure how many digits displayed using spinner (next of hashing).

### Deleting nodes
For deleting nodes, you can select any and click in Delete Node in the Nodes Manager (green color).

### Putting resources
For putting a resource, select the button Put in the Services Panel (red color). It displays a file chooser, select the file to put and select Put. In the Ring Panel is displayed in green color the routing jumps for lookup and blue color the resource transfer.

![](imgs/20180415-165509.png)

![](imgs/20180415-165529.png)

The resources are stored in build/dhash/node_name. In this folder, you must find in root all resources put that will correspond to the node. To see this folder, selects the node and click in open button.

### Getting resources
For getting resource, select button Get in the Services Panel (red color). It
displays a dialog, sets resource name (file name, sensitive case) and select Get. In the Ring Panel is displayed in red color the routing jumps for lookup and blue color the resource transfer.

![](imgs/20180415-165808.png)

![](imgs/20180415-165824.png)

The resources obtained from get are stored into build/dhash/node_name/gets.

### Hashing utilities
To see hashing utilities ,select the arrow or drag the part referred of color red, must sees like:

![](imgs/20180415-170050.png)

![](imgs/20180415-170109.png)

You can generate hashing in 3 ways:
- Generate Hashing: Generates hashing from a String sets in the input.
- Select a File: Generates hashing of file name.
- Select a Folder: Generates hashing from a folder. Finds all files into this folder and generates hashing of file name.

![](imgs/20180415-170240.png)

## Peer to peer standalone network interface

This works in the same way as data structure GUI. The only difference is the exit button, this button is used for exit the node correctly. Besides, this uses the local machine name to create the p2p node. You cannot start more than one standalone network node by machine (you will get network ports conflicts)

**Note**: You MUST used the exit button when you wants that the node exit correctly.

![](imgs/20180418-220845.png)

You can send the following properties for specific configuration:

| Property        | Description           | Default |
| ------------- |:-------------:|:-------------:|
| ui-network.node-name | Defines the node name to use to create the p2p node. If this property is not defined, the application is going to try to find a suitable ip as node name | - |
| logging.level.co.edu.uniquindio.dhash.resource.LogProgressStatus  | Log level for transferring. In DEBUG, you can see the whole process of Get and Put      | INFO |

Those properties can be sent by -D or -- arguments in boot up, for instance, `java -jar <jarname>.jar --standalone-network.node-name=10.2.1.5`

## Peer to peer standalone network
This is a standalone network without graphic interface. This uses the local machine name to create the p2p node. You cannot start more than one standalone network node by machine (you will get network ports conflicts).

You can send the following properties for specific configuration:

| Property        | Description           | Default |
| ------------- |:-------------:|:-------------:|
| standalone-network.node-name | Defines the node name to use to create the p2p node. If this property is not defined, the application is going to try to find a suitable ip as node name | - |
| logging.level.co.edu.uniquindio.dhash.resource.LogProgressStatus  | Log level for transferring. In DEBUG, you can see the whole process of Get and Put      | INFO |

Those properties can be sent by -D or -- arguments in boot up, for instance, `java -jar <jarname>.jar --standalone-network.node-name=10.2.1.5`

## Using layers as dependencies
Add the following dependencies to your project to use Chord, DHash and Communication layers in your own project.

**Note**: This dependencies are Spring Boot Starters, so, your project must use Spring Boot

- Chord: [![Maven Central](https://maven-badges.herokuapp.com/maven-central/com.github.estigma88/jdhtuq-chord-spring-boot-starter/badge.svg)](https://maven-badges.herokuapp.com/maven-central/com.github.estigma88/jdhtuq-chord-spring-boot-starter)
- DHash: [![Maven Central](https://maven-badges.herokuapp.com/maven-central/com.github.estigma88/jdhtuq-dhash-spring-boot-starter/badge.svg)](https://maven-badges.herokuapp.com/maven-central/com.github.estigma88/jdhtuq-dhash-spring-boot-starter)
- Communication: Use one of the following implementations
    - Data Structure: [![Maven Central](https://maven-badges.herokuapp.com/maven-central/com.github.estigma88/jdhtuq-data-structure-communication-spring-boot-starter/badge.svg)](https://maven-badges.herokuapp.com/maven-central/com.github.estigma88/jdhtuq-data-structure-communication-spring-boot-starter)
    - Sockets: [![Maven Central](https://maven-badges.herokuapp.com/maven-central/com.github.estigma88/jdhtuq-socket-communication-spring-boot-starter/badge.svg)](https://maven-badges.herokuapp.com/maven-central/com.github.estigma88/jdhtuq-socket-communication-spring-boot-starter)

## Integration tests
We created some integration tests using Cucumber to demonstrate the behavior of the network in a real close scenario.
The machine where we tested those had the following specifications:
* Memory: 15,6 GiB
* Processor: Intel® Core™ i7-7500U CPU @ 2.70GHz × 4
* SO: Ubuntu 16.04.5 LTS 64-bit
* Disk: 387,9 GB
### Integration tests for data structure peer to peer simulation
To run these integration tests you should do the following (the whole features is going to be run)(10:50 minutes):
* Clone the repository
* Run `gradlew :it:data-structure-it:clean`
* Run `gradlew :it:data-structure-it:build`
* Run `gradlew :it:data-structure-it:ittest`

You can find the features - gherkin scenarios [here](https://github.com/estigma88/jdhtuq/tree/master/it/data-structure-it/src/ittest/resources/features)

### Integration tests for socket - network peer to peer simulation
These integrations tests require the following setup in your machine:
* Docker
* Docker compose

To run these integration tests you should do the following:
* Clone the repository
* There are seven features to run, you must run one at the time:
  * ring-creation.feature (2:20 minutes)
  * puts.feature (2:20 minutes)
  * gets.feature (2:20 minutes)
  * new-node.feature (4:40 minutes)
  * offline-node.feature (4:20 minutes)
  * leave-node.feature (2:30 minutes)
  * leave-all-nodes.feature (5:30 minutes)

* **You must execute the following commands with a user with rights to access Docker process locally**
* Run `gradlew :it:socket-it:clean`
* Run `gradlew :it:socket-it:build`
* Run `gradlew -Dcucumber.options="classpath:features/{featureName}.feature --plugin pretty"  :it:socket-it:ittest`, where {featureName} is the name of the feature you want to run, for instance 'gets'

You can find the features - gherkin scenarios [here](https://github.com/estigma88/jdhtuq/tree/master/it/socket-it/src/ittest/resources/features)

