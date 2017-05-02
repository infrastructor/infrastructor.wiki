# Reference
## Inventory
### Inline Inventory
Inline Inventory defines a set of node to setup within the same file where setup scenario is defined:
```groovy
inlineInventory {
    // single line declaration
    node id: 'node_A', host: 'server-1', port: 22, username: 'devops', password: 'secret', keyfile: 'private.key', tags: [web: true, priority: 1], metadata: [message: 'any data you want to associate with this node']  
    node id: 'node_B', host: 'server-2', port: 22, username: 'devops', password: 'secret', keyfile: 'private.key', tags: [web: false, priority: 2], metadata: [mydata: 'another data here'] 
    // mixed declaration
    node(id: 'node_C', host: 'server-3'., port: 22) {
        username = 'devops'
        keyfile = 'another.key'
        tags = [db: true, priority: 0]
    }
    // multiline declaration
    node {
        host = 'server-4'
        username = 'devops'
        keyfile  = 'devops.key'
        tags     = [monitoring: true]
    }
}.setup {
    // setup actions will be here
}
```
A node can have following attributes:

| Attribute Name | Type   | Required | Default Value | Description      |
| -------------- | ------ | -------- | ------------- | ---------------- |
| id | String | no | '' | define a node id |
| host | String | yes | '' | host IP or host name |
| port | Integer | no | 22 | ssh port to connect to |
| username | String | yes | '' | SSH user name |
| keyfile | String | no | '' | path to SSH private key file |
| tags | Map | no | [:] | A map of tags (key-value pair) to group nodes by |
| metadata | Map | no | [:] | any metadata to associate with the node |
#### examples
Define an inline inventory with 2 nodes and a simple setup script:
```groovy
inlineInventory {
    node host: 'mywebhost', username: 'devops', keyfile: 'path/to/private.key', tags: [web: true]
    node host: 'mydbhost',  username: 'devops', keyfile: 'path/to/private.key', tags: [db: true]
}.setup {
    nodes(parallel: 2) { // run on all nodes
        shell sudo: true, command: 'apt update'
        shell 'sudo apt install docker.io'
    }
    nodes(tags: {'db:true'}) {
        shell 'docker run -p 3306:3306 -e MYSQL_ROOT_PASSWORD=$MYSQLROOTPASS mysql:latest'
    }
    nodes(tags: {'db:true'}) {
        shell 'docker run -p 8080:8080 tomcat:latest'
    }
}
```
MYSQLROOTPASS will be substituted during execution:
```
infrastructor run -f example.groovy -v MYSQLROOTPASS=mysecret
```



### Inline Docker Inventory
### Aws Inbentory
### Managed Aws Inventory 
## Actions
### directory
### fetch
### file
### upload
### group
### insertBlock
### replace
### shell
### template
### user
### waitForPort

