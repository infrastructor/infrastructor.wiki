List of implemented inventories:
* [Inline Inventory](#inline-inventory)
* [File Inventory](#file-inventory)
* [AWS Inventory](#aws-inventory)
* [Managed AWS Inventory (experimental)](#managed-aws-inventory-experimental)
* [Inline Docker Inventory (experimental)](#inline-docker-inventory-experimental)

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
  }.provision {
    // setup actions will be here
  }
```
A node can have following attributes:

| Attribute | Type    | Optional | Default Value | Description                                       |
| --------- | ------- | -------- | ------------- | ------------------------------------------------- |
| id        | String  | yes      | empty         | define a node id                                  |
| host      | String  | no       | empty         | host IP or host name                              |
| port      | Integer | yes      | 22            | ssh port to connect to                            |
| username  | String  | no       | empty         | SSH user name                                     |
| password  | String  | yes      | empty         | SSH password                                      |
| keyfile   | String  | yes      | empty         | path to SSH private key file                      |
| tags      | Map     | yes      | empty         | a map of tags (key/value pairs) to group nodes by |
| metadata  | Map     | yes      | empty         | any metadata to associate with the node           |

#### Examples
##### example 1
Define an inline inventory with 2 nodes and a simple setup script:
```groovy
inlineInventory {
    node host: 'mywebhost', username: 'devops', keyfile: 'path/to/private.key', tags: [web: true]
    node host: 'mydbhost',  username: 'devops', keyfile: 'path/to/private.key', tags: [db: true]
  }.provision {
    task name: 'install common packages', parallel: 2, actions: { // run on all nodes
      shell sudo: true, command: 'apt update'
      shell 'sudo apt install docker.io'
    }
    task name: 'run a mysql docker container', filter: {'db:true'}, actions: {
      // run on nodes where 'db:true' tag exists
      shell 'docker run -p 3306:3306 -e MYSQL_ROOT_PASSWORD=$MYSQL_ROOT_PASSWORD mysql:latest'
    }
    task name: 'run a tomcat docker container', filter: {'web:true'}, actions: {
      // run on nodes where 'web:true' tag exists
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
  }.provision {
    task parallel: 5, actions: {
      shell "sudo apt update"
      ['tmux', 'htop', 'mc'].each { pkg ->
        shell sudo: true, command: "apt install $pkg -y"
      }
    }
  }
```

### File Inventory

Defines an inventory in the external file

| Attribute | Type         | Optional | Default Value | Description                                       |
| --------- | ------------ | -------- | ------------- | ------------------------------------------------- |
| files     | String, List | no       | empty         | inventory file paths                              |
| params    | Map          | yes      | empty         | a map of properties to pass to inventory                        |
| provision | Closure      | yes      | empty         | a provisioning plan to run                        |

#### Examples
my_inventory.groovy:
```groovy
node host: 'mywebhost', username: 'devops', keyfile: 'path/to/private.key', tags: [web: true]
node host: 'mydbhost',  username: 'devops', keyfile: 'path/to/private.key', tags: [db: true]
```
provisioning.groovy:
```groovy
fileInventory("my_inventory.groovy").provision {
  task name: 'simple task', actions: {
    // some actions here
  }
}
```
Alternative syntax examples:
```groovy
fileInventory(files: "my_inventory.groovy").provision {
  task name: 'simple task', actions: {
    // some actions here
  }
}
```
```groovy
fileInventory files: "my_inventory.groovy", provision: {
  task name: 'simple task', actions: {
    // some actions here
  }
}
```

Nodes from two inventory files will be united to a single one. Duplicates will not be removed, but all added to the result inventory:
```groovy
fileInventory files: ["my_inventory.groovy", "another_inventory.groovy"], provision: {
  task name: 'simple task', actions: {
    // some actions here
  }
}
```
```groovy
fileInventory("my_inventory.groovy", "another_inventory.groovy").provision: {
  task name: 'simple task', actions: {
    // some actions here
  }
}
```

Passing parameters to an inventory file:
```groovy
node host: 'mywebhost', username: 'devops', keyfile: KEYFILE, tags: [web: true]
node host: 'mydbhost',  username: 'devops', keyfile: KEYFILE, tags: [db: true]
```
```groovy
fileInventory(files: "my_inventory.groovy", params: [KEYFILE: 'path/to/private.key']).provision {
  task name: 'simple task', actions: {
    // some actions here
  }
}
```

### AWS Inventory
AWS Inventory allows you to select a set of running AWS instances and provision them with Infrastructor.

It is possible to define which instances are part of an inventory as well as how to establish an SSH connection to them:
```groovy
awsInventory(AWS_ACCESS_KEY_ID, AWS_SECRET_KEY, AWS_REGION) {
    username = 'ubuntu'
    keyfile  = 'resources/aws/aws_infrastructor_ci'
    usePublicIp = true
    tags = [managed: 'true'] // all hosts with tag "managed = true" will be added to inventory.
  }.provision {
    // setup logic will be here
  }
```
Then we can run some tasks. Let's print all nodes from the inventory:
```groovy
awsInventory(AWS_ACCESS_KEY_ID, AWS_SECRET_KEY, AWS_REGION) {
    username = 'ubuntu'
    keyfile  = 'resources/aws/aws_infrastructor_ci'
    usePublicIp = true
    tags = [managed: 'true'] // all hosts with tag "managed = true" will be added to inventory.
  }.provision {
    task name: 'example', actions: {
      info "Node ID: ${node.id}"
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
  }.provision {
    task name: 'example', actions: {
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
  }.provision {
    task filter: {'db:true'}, actions: {
      shell "docker run -p 3306:3306 -e MYSQL_ROOT_PASSWORD=$MYSQL_ROOT_PASSWORD mysql:latest"
    }
    // supposing that we have 2 instances with tag "web=true" and we want to setup them in parallel
    task filter: {'web:true'}, parallel: 2, actions: {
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

### Managed AWS Inventory (experimental)

With Managed AWS Inventory you just need to define a target inventory state: all missing EC2 instances will be created, all redundant instances will be removed.

Let's define a managed inventory with a single EC2 instance:
```groovy
managedAwsInventory(AWS_ACCESS_KEY_ID, AWS_SECRET_KEY, AWS_REGION) {
  ec2(tags: [managed: true], username: 'ubuntu', keyfile: 'ssh/private.key') {
    node {
      name = 'my-ec2-instance'
      imageId = 'ami-XXXXXXXX'
      instanceType = 't2.micro'
      subnetId = 'subnet-XXXXXXXX'
      keyName = 'my_existing_key'
      securityGroupIds = ['sg-XXXXXXXX', sg-YYYYYYYY]
    }
  }
}.provision {
  task filter: {'aws:state:removed' && 'aws:name:my-ec2-instance'}, actions: {
    // this part will be run if my-ec2-instance is going to be terminated
    // this could be useful if we want to migrate services from one node to another
    // for example, we can backup and fetch some data here
    // since removed instances are not part of the inventory definition, there is no way to define
    // a node specific username, keyfile and usePublicIp properties. The default properties from ec2
    // definition will be used.
  }

  task filter: {'aws:state:created' && 'aws:name:my-ec2-instance'}, actions: {
    // this part will be run if my-ec2-instance is going to be created
    // In case of service migration we can search for a backup created on a previous step
    // and then apply the backup for a new node provisioning
  }

  task filter: {'aws:state:updated' && 'aws:name:my-ec2-instance'}, actions: {
    // in this case changes which do not require instance termination have been detected,
    // e.g. tags or security groups changes
  }
}
```
In the example above _ec2_ defines which instances a part of a managed set: each EC2 instance in the region with tag "managed=true" considered as a part of managed set. The target state of the managed set is also defined: only one instance (my-ec2-instance) must exist. If during execution of the script _my-ec2-instance_ does not exist it will be created. If any other instances already exist they will be terminated.
In general a sequence of actions is:
1. Find all existing EC2 instance in the specified region with specified tags.
2. Compare current and target sets to determine which instance to create, terminate, update or don't touch.
3. Create new instances
4. Update instances
5. Run provisioning
6. Terminate instances

#### ec2

| Attribute    | Type             | Description                                         |
| ------------ | ---------------- | --------------------------------------------------- |
| parallel     | Integer          | The number of threads to use to modify an inventory |
| tags         | Map              | A set of tags to identify managed nodes             |
| username     | Map              | A default value for node's username property        |
| keyfile      | Map              | A default value for node's keyfile property         |
| usePublicIp  | Map              | indicate which IP to use to connect to an instance  |

#### node

| Attribute        | Type             | Description                                         |
| ---------------- | ---------------- | --------------------------------------------------- |
| name             | Integer          | The number of threads to use to modify an inventory |
| imageId          | Map              | AMI ID of the EC2 instance                          |
| instanceType     | String           | EC2 instance type (e.g. t2.micro)                   |
| subnetId         | String           | EC2 subnet Id                                       |
| keyName          | String           | EC2 keyname                                         |
| securityGroupIds | Set              | A set of security groups for an instance            |
| tags             | Map              | Additional tags to associate with an instance       |
| username         | String           | SSH username                                        |
| keyfile          | String           | SSH private key file                                |
| port             | Integer          | SSH port                                            |
| metadata         | Map              | any additional data to associate with an instance   |
| privateIp        | String           | a private ip for an instance                        |

#### tags processing
Infrastructor automatically maps EC2 instance tags to Node tags:

| EC2 Property | Node Tag         |
| ------------ | ---------------- |
| imageId      | aws:imageid      |
| subnetId     | aws:subnetid     |
| instanceType | aws:instancetype |
| keyname      | aws:keyname      |
| publicIp     | aws:publicip     |
| privateIp    | aws:privateip    |
| name         | aws:name         |

Plus some special tags:
* aws:state:created - if instance has been created during this setup
* aws:state:removed - if instance is going to be terminated after this setup
* aws:state:updated - if instance has been updated during this setup

All tags specified in ec2 {} declaration will be added to Node as is. You can also define a default _username_ and _keyfile_ for all nodes. The default username and keyfile are also used to connect to instances which are going to be terminated and have no definition. If you want to define a node specific username and a keyfile you can do it using the node definition section:
```groovy
managedAwsInventory(AWS_ACCESS_KEY_ID, AWS_SECRET_KEY, AWS_REGION) {
  ec2(tags: [managed: true], username: 'ubuntu', keyfile: 'ssh/private.key') {
    node {
      name = 'my-ec2-instance'
      imageId = 'ami-XXXXXXXX'
      instanceType = 't2.micro'
      subnetId = 'subnet-XXXXXXXX'
      keyName = 'my_existing_key'
      securityGroupIds = ['sg-XXXXXXXX', sg-YYYYYYYY]
      tags = [web: true, priority: 1]
    }
  }
}.provision {}
```
#### route53
Managed AWS inventory provides basic support for domain records management with AWS Route53 service.

```groovy
managedAwsInventory(AWS_ACCESS_KEY_ID, AWS_SECRET_KEY, AWS_REGION) {
  ec2(tags: [managed: true]) {
    node {
      name = 'my-ec2-instance'
      imageId = 'ami-XXXXXXXX'
      instanceType = 't2.micro'
      subnetId = 'subnet-XXXXXXXX'
      keyName = 'my_existing_key'
      securityGroupIds = ['sg-XXXXXXXX', sg-YYYYYYYY]
      username = "ubuntu"
      keyfile = "keyfile/path/my_existing_key"
      tags = ['front-server': true]
    }
  }

  route53(hostedZoneId: 'ZZZZZZZZZZZZZZ') {
    recordSet(type: 'A', name: 'myservice.mydomain.io') {
      ttl = 600
      resources = {'front-server:true'}
      usePublicIp = true
    }
  }
}.provision {}
```
In the example above a single EC2 instance will be created first. After that Infrastructor will search for instances match {'front-server:true'} criteria and create an A-type DNS record using their public IP addresses. In case no instance have been found using the criteria specified, but there is a pre-existing DNS record - the record will be deleted.

### Inline Docker Inventory (experimental)
Inline docker inventory can be useful for a testing purpose. It provides very simple functionality:
- start a set of docker containers before running setup logic
- remove all started containers after running setup logic

#### Examples
```groovy
def inventory = inlineDockerInventory {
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
}

inventory.provision {
  task filter: {'monitoring:true'}, actions: {
    // run provisioning here
  }
  task filter: {'as:devops' && 'db:true'}, actions: {
    // run provisioning here
  }
  task filter: {'as:devops' && 'web:true'}, actions: {
    // run provisioning here
  }
}

inventory.shutdown()
```
