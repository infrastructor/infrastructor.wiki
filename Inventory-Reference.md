### Inline Inventory
Inline Inventory defines a set of node to setup within the same file where setup scenario is defined:
```groovy
inlineInventory {
    // single line declaration
    node host: 'server-1', username: 'devops', keyfile: 'private.key', tags: [web: true]  
    node host: 'server-2', username: 'devops', password: 'secret', tags: [db: true, priority: 2]
    // mixed declaration
    node(id: 'node_A', host: 'server-3') {
      username = 'devops'
      keyfile = 'another.key'
      tags = [db: true, priority: 0]
    }
    // multiline declaration
    node {
      id = 'node_B'
      host = 'server-4'
      username = 'devops'
      keyfile  = 'devops.key'
      tags     = [monitoring: true, priority: 2]
      metadata = [mydata: 'some data here']
    }
  }.setup {
    // setup actions will be here
  }
```
A node can have following attributes:

| Attribute | Type | Optional | Default Value | Description |
| -------------- | ------ | -------- | ------------- | ---------------- |
| id | String | yes | empty string | define a node id |
| host | String | no | empty string | host IP or host name |
| port | Integer | yes | 22 | ssh port to connect to |
| username | String | no | empty string | SSH user name |
| password | String | yes | empty string | SSH password |
| keyfile | String | yes | empty string | path to SSH private key file |
| tags | Map | yes | empty map | a map of tags (key/value pairs) to group nodes by |
| metadata | Map | yes | empty map | any metadata to associate with the node |
#### Examples
##### example 1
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
      shell 'docker run -p 3306:3306 -e MYSQL_ROOT_PASSWORD=$MYSQL_ROOT_PASSWORD mysql:latest'
    }
    nodes(tags: {'db:true'}) {
      shell 'docker run -p 8080:8080 tomcat:latest'
    }
  }
```
MYSQL_ROOT_PASSWORD will be substituted during execution:
```
infrastructor run -f example.groovy -v MYSQL_ROOT_PASSWORD=mysecret
```
##### example 2
Use some Groovy syntax sugar for inline inventory declaration:
```groovy
inlineInventory {
    (0..4).each {
      node {
        host = "webserver-$it"
        username = 'devops'
        keyfile = 'path/to/private.key'
        tags = [web: true]
      }
    }
  }.setup {
    nodes(parallel: 5) {
      shell "sudo apt update"
      ['tmux', 'htop', 'mc'].each { pkg ->
        shell sudo: true, command: "apt install $pkg -y"
      }
    }
  }
```

### Inline Docker Inventory
Inline docker inventory can be useful for a testing purpose. It provides very simple functionality:
- start a set of docker containers before running setup logic
- remove all started containers after running setup logic

#### Examples
```groovy
inlineDockerInventory {
  node {
    image = 'infrastructor/ubuntu-sshd'
    tags  = ['as': 'root', monitoring: true]
    username = 'root'
    keyfile = 'resources/itest.pem'
  }
  node {
    image = 'infrastructor/ubuntu-sshd'
    tags  = ['as': 'devops', 'db': 'true']
    username = 'devops'
    password = 'devops'
  }
  node {
    image = 'infrastructor/ubuntu-sshd'
    tags  = ['as': 'devops', 'web': 'true']
    username = 'devops'
    password = 'devops'
  }
}.setup {
  nodes(tags: {'monitoring:true'}) {
    // run provisioning here
  }
  nodes(tags: {'as:devops' && 'db:true'}) {
    // run provisioning here
  }
  nodes(tags: {'as:devops' && 'web:true'}) {
    // run provisioning here
  }
}
```

### Aws Inventory
Aws Inventory allows you to define a set of running AWS nodes to be managed with the Infrastructor.
It is possible to group existing nodes and run provisioning for them.

1. Define which instances are part of an inventory as well as how to establish an SSH connection to them:
```groovy
awsInventory(AWS_ACCESS_KEY_ID, AWS_SECRET_KEY, AWS_REGION) {
    username = 'ubuntu'
    keyfile  = 'resources/aws/aws_infrastructor_ci'
    usePublicIp = true
    tags = [managed: 'true'] // all hosts with tag "managed = true" will be added to inventory.
  }.setup {
    // setup logic will be here
  }
```
2. Let's print all nodes from the inventory:
```groovy
awsInventory(AWS_ACCESS_KEY_ID, AWS_SECRET_KEY, AWS_REGION) {
    username = 'ubuntu'
    keyfile  = 'resources/aws/aws_infrastructor_ci'
    usePublicIp = true
    tags = [managed: 'true'] // all hosts with tag "managed = true" will be added to inventory.
  }.setup {
    nodes {
      println "Node ID: ${node.id}"
    }
  }
```

The scripts above can be run from the command line:
```
infrastructor run -f setup.groovy \
 -v AWS_ACCESS_KEY_ID="your AWS access key here" \
 -v AWS_SECRET_KEY=|"your AWS access secret key here" \
 -v AWS_REGION="your AWS region here"
```

Let's install some packages using apt:
```groovy
awsInventory(AWS_ACCESS_KEY_ID, AWS_SECRET_KEY, AWS_REGION) {
    username = 'ubuntu'
    keyfile  = 'resources/aws/aws_infrastructor_ci'
    usePublicIp = true
    tags = [managed: 'true'] // all hosts with tag "managed = true" will be added to inventory.
  }.setup {
    nodes {
      shell "sudo apt update"
      ['mc', 'tmux', 'htop'].each {
        shell sudo: true, command: "apt install $it -y"
      }
    }
  }
```
All examples above use tag "managed = true" as a sign that the EC2 instance is a part of inventory. If instances have more than just one tag, we can group them and apply specific setup for each group:

```groovy
awsInventory(AWS_ACCESS_KEY_ID, AWS_SECRET_KEY, AWS_REGION) {
    username = 'ubuntu'
    keyfile  = 'resources/aws/aws_infrastructor_ci'
    usePublicIp = true
    // all hosts with tag "managed = true" will be added to inventory.
    tags = [managed: 'true']
  }.setup {
    nodes(tags: {'db:true'}) {
      shell "docker run -p 3306:3306 -e MYSQL_ROOT_PASSWORD=$MYSQL_ROOT_PASSWORD mysql:latest"
    }
    // supposing that we have 2 instances with tag "web=true" and we want to setup them in parallel
    nodes(tags: {'web:true'}, parallel: 2) {
      shell "docker run -p 8080:8080 tomcat:latest"
    }
  }
```
So we can run the script above:
```
infrastructor run -f setup.groovy \
 -v AWS_ACCESS_KEY_ID="your AWS access key here" \
 -v AWS_SECRET_KEY=|"your AWS access secret key here" \
 -v AWS_REGION="your AWS region here" \
 -v MYSQL_ROOT_PASSWORD="mysql root password here"
```

The Aws Inventory is a read-only inventory: it does not create or remove EC2 instances. It just scans for existing ones and apply provisioning actions. If you want to managed state of the EC2 instances (create/remove/update) please take a look at Managed Aws Inventory.

### Managed Aws Inventory
