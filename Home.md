# Reference
## Inventory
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
### Aws Inventory
### Managed Aws Inventory
## Actions
### directory
Create a new directory.

| Attribute | Type | Optional | Default Value | Description |
| -------------- | ------ | -------- | ------------- | ---------------- |
| sudo | boolean | yes | false | run command with sudo |
| target | String | no | empty | directory path |
| owner | String | yes | empty | set owner of the directory |
| group | String | yes | empty | set group of the directory |
| mode | String | yes | empty  | mode of the directory  |
#### Examples
```groovy
inlineInventory {
  node {
    host = 'localhost'
    port = 10022
    username = 'devops'
    password = 'devops'
  }
}.setup {
  nodes {
    directory {
      sudo = true
      target = '/etc/myservice'
      owner = 'myservice'
      group = 'myservice'
      mode = '0600'
    }
  }
}
```
### fetch
Fetch a file from remote node.

| Attribute | Type | Optional | Default Value | Description |
| -------------- | ------ | -------- | ------------- | ---------------- |
| sudo | boolean | yes | false | run command with sudo |
| source | boolean | no | empty | file to fetch |
| target | boolean | no | empty | destination file name |
##### Examples
```groovy
inlineInventory {
  node {
    host = 'localhost'
    port = 10022
    username = 'devops'
    password = 'devops'
  }
}.setup {
  nodes {
    fetch sudo: true, source: '/var/log/syslog', target: '/tmp/syslog'
  }
}
```

### file
Create a file with a specific content.

| Attribute | Type | Optional | Default Value | Description |
| -------------- | ------ | -------- | ------------- | ---------------- |
| sudo | boolean | yes | false | run command with sudo |
| target | String | no | empty | destination file name |
| content | String | yes | empty | content to write to the file |
| owner | String | yes | empty | set owner of the file |
| group | String | yes | empty | set group of the file |
| mode | String | yes | empty  | mode of the file |
##### Examples
```groovy
inlineInventory {
  node {
    host = 'localhost'
    port = 10022
    username = 'devops'
    password = 'devops'
  }
}.setup {
  nodes {
    file {
      sudo = true
      target = '/etc/myservice/config.conf'
      content = 'service.property=value'
      owner = 'devops'
      group = 'devops'
      mode = '600'
    }
  }
}
```
### upload
Upload a file to a host.

| Attribute | Type | Optional | Default Value | Description |
| -------------- | ------ | -------- | ------------- | ---------------- |
| sudo | boolean | yes | false | run command with sudo |
| source | String | no | empty | source file path |
| target | String | no | empty | target file path |
| owner | String | yes | empty | set owner of the file |
| group | String | yes | empty | set group of the file |
| mode | String | yes | empty  | mode of the file |
##### Examples
```groovy
inlineInventory {
  node {
    host = 'localhost'
    port = 10022
    username = 'devops'
    password = 'devops'
  }
}.setup {
  nodes {
    upload {
      sudo = true
      target = '/etc/myservice/config.conf'
      source = 'configs/config.conf' // relative path can be also used
      owner = 'devops'
      group = 'devops'
      mode = '600'
    }
  }
}
```
### group
Create a group.

| Attribute | Type | Optional | Default Value | Description |
| -------------- | ------ | -------- | ------------- | ---------------- |
| sudo | boolean | yes | false | run command with sudo |
| name | String | no | empty | group name |
| gid | Integer | yes | empty | group id |
##### Examples
```groovy
inlineInventory {
  node {
    host = 'localhost'
    port = 10022
    username = 'devops'
    password = 'devops'
  }
}.setup {
  nodes {
    group name: 'docker'
    group name: 'tomcat', gid: 1234
    group(sudo: true) {
      name = 'devops'
      gid  = 7777
    }
  }
}
```
### insertBlock
Insert a block of text into a file

| Attribute | Type | Optional | Default Value | Description |
| -------------- | ------ | -------- | ------------- | ---------------- |
| sudo | boolean | yes | false | run command with sudo |
| block | String | no | empty | a text block to insert |
| position | Enum Integer | yes | START | where to insert the block: START or END |
| target | String | no | empty | target file path |
| owner | String | yes | empty | set owner of the file |
| group | String | yes | empty | set group of the file |
| mode | String | yes | empty  | mode of the file |
##### Examples
```groovy
inlineInventory {
  node {
    host = 'localhost'
    port = 10022
    username = 'devops'
    password = 'devops'
  }
}.setup {
  nodes {
    insertBlock(sudo: true) {
      block = 'property=value'
      position = END
      target = '/etc/myservice/myservice.conf'
      owner = 'myservice'
      group = 'myservice'
      mode = '600'
    }
  }
}
```
### replace
Replace a text block in a file using regexp

| Attribute | Type | Optional | Default Value | Description |
| -------------- | ------ | -------- | ------------- | ---------------- |
| sudo | boolean | yes | false | run command with sudo |
| regexp | String | no | empty | a regular expression to search a block to replace |
| content | String | yes | empty | a replacement content |
| all | boolean | yes | false | if true replace all occurrences |
| target | String | no | empty | target file path |
| owner | String | yes | empty | set owner of the file |
| group | String | yes | empty | set group of the file |
| mode | String | yes | empty  | mode of the file |
##### Examples
```groovy
inlineInventory {
  node {
    host = 'localhost'
    port = 10022
    username = 'devops'
    password = 'devops'
  }
}.setup {
  nodes {
    file {
      target  = '/tmp/test.txt'
      content = """\
      line 1
      line 2
      """
    }

    replace {
      target  = '/tmp/test.txt'
      regexp  = /(?m)line/
      content = "another"
      all     = true
      owner   = 'myservice'
      group   = 'myservice'
      mode    = '600'
    }

    // content of /tmp/test.txt will be
    // another 1
    // another 2
  }
}
```
### shell
Run a shell command.

| Attribute | Type | Optional | Default Value | Description |
| -------------- | ------ | -------- | ------------- | ---------------- |
| sudo | boolean | yes | false | run command with sudo |
| command | String | no | false | a command to run |

##### Examples
```groovy
inlineInventory {
  node {
    host = 'localhost'
    port = 10022
    username = 'devops'
    password = 'devops'
  }
}.setup {
  nodes {
    shell sudo: true, command: "apt update"
    shell "sudo apt update"
    shell(sudo: true) {
      command = 'apt update'
    }
    shell {
      sudo = true
      command = 'apt update'
    }
  }
}
```

### template
Create a text file based on given template.
groovy.text.SimpleTemplateEngine is used for template processing.

| Attribute | Type | Optional | Default Value | Description |
| -------------- | ------ | -------- | ------------- | ---------------- |
| sudo | boolean | yes | false | run command with sudo |
| source | String | no | empty | path to template file |
| bindings | Map | yes | empty | a map of properties to substitute with |
| target | String | no | empty | target file path |
| owner | String | yes | empty | set owner of the file |
| group | String | yes | empty | set group of the file |
| mode | String | yes | empty  | mode of the file |

##### Examples
mytemplate.txt:
```
database.host=${databaseHost}
database.host=${databasePort}
```
Setup script:
```groovy
inlineInventory {
  node {
    host = 'localhost'
    port = 10022
    username = 'devops'
    password = 'devops'
  }
}.setup {
  nodes {
    template {
      source = 'mytemplate.txt'
      target = '/etc/myservice/myservice.conf'
      bindings = [
        databaseHost: "mydbhost",
        databasePort: 3306
      ]
      owner = 'devops'
      group = 'devops'
      mode = '600'
    }
  }
}
```
Result /etc/myservice/myservice.conf:
```
database.host=mydbhost
database.host=3306
```

### user
Create a user.

| Attribute | Type | Optional | Default Value | Description |
| --------- | ---- | -------- | ------------- | ----------- |
| sudo  | boolean | yes | false | run command with sudo |
| name  | String  | no  | empty | user's name |
| uid   | String  | yes | empty | user's uid |
| shell | String  | yes | empty | user's  shell |
| home  | String  | yes | empty | user's home directory |

##### Examples
```groovy
inlineInventory {
  node {
    host = 'localhost'
    port = 10022
    username = 'devops'
    password = 'devops'
  }
}.setup {
  nodes {
    user name: 'devops', uid: 1001, home: '/home/devops', shell: '/bin/bash'
  }
}
```

### waitForPort
Wait for node's port is accepting connections.

| Attribute | Type | Optional | Default Value | Description |
| --------- | ---- | -------- | ------------- | ----------- |
| port      | Integer | no  | 0 | port to wait for |
| deplay    | Integer | yes | 1000  | delay between attempts (ms) |
| attempts  | Integer | yes | 3     | amount of attempts |

##### Examples
```groovy
inlineInventory {
  node {
    host = 'localhost'
    port = 10022
    username = 'devops'
    password = 'devops'
  }
}.setup {
  nodes {
    waitForPort(port: 22, delay: 5000, attempts: 50)
  }
}
```
