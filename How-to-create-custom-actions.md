Infrastructor provides a simple way to define and register custom actions. It can help to keep code base clean and reuse logic across multiple provisioning scripts. There is no need to modify and rebuild Infrastructor from sources. All custom actions can be part of a provisioning code base and can be stored in the same repository.

## Local actions

Local actions are defined in the same file where a provisioning plan is defined. To define a custom action you need to create a closure which can use existing actions. Then the action can be registered using [action](https://github.com/infrastructor/infrastructor/wiki/Action-Reference#action) function with a given name: 

```groovy
// custom action definition 
action name: 'print_uptime', closure: {
    def result = shell 'uptime'
    info "$node.id uptime: ${result.output.trim()}"
}

// define an inline docker inventory with a single node
def inventory = inlineDockerInventory { 
    node(id: "node-x") {
        image    = 'infrastructor/ubuntu-sshd'
        username = 'devops'
        password = 'devops'
    }
}

// run a provisioning plan
inventory.provision {
    task name: 'example', actions: {
        // the custom action is avalable in the node execution context
        print_uptime() 
    }
}

inventory.shutdown()
```

It is possible to pass parameter to custom actions. Such actions support multiple notations of definition:
```groovy
// custom action definition 
action name: 'aptInstall', closure: { params ->
    info "installing package $params.name"
    if (params.updateCache) { 
        shell user: 'root', command: 'apt update' 
    }
    shell user: 'root', command: "apt install $params.name -y"
}

// define an inline docker inventory with a single node
def inventory = inlineDockerInventory { 
    node {
        id = "node-x"
        image = 'infrastructor/ubuntu-sshd'
        username = 'devops'
        password = 'devops'
    }
}

// run a provisioning plan
inventory.provision {
    task name: 'this is a simple task to run', parallel: 1, actions: {
        // single-line syntax
        aptInstall name: 'tmux', updateCache: true
        
        // multiline syntax
        aptInstall {
            name = 'mc'
            updateCache = true
        }

        // mixed syntax
        aptInstall(update: true) {
            name = 'htop'
            updateCache = true
        }  
    }
}

inventory.shutdown()
```

## External actions

In order to use a custom action in serveral provisioning scripts it can be defined in a separated file. Then the action can be loaded using 'load' function.

_print_uptime.groovy:_
```groovy
return {
    def result = shell 'uptime'
    info "$node.id uptime: ${result.output.trim()}"
}
```
_provision.groovy:_
```groovy
action name: 'print_uptime', closure: load('print_uptime.groovy')

// define an inline docker inventory with a single node
def inventory = inlineDockerInventory { 
    node(id: "node-x") {
        image    = 'infrastructor/ubuntu-sshd'
        username = 'devops'
        password = 'devops'
    }
}

// run a provisioning plan
inventory.provision {
    task name: 'example', actions: {
        // the custom action is avalable in the node execution context
        print_uptime() 
    }
}

inventory.shutdown()
```

## Modules

To simplify definition of multiple actions we can create a module. Module can be loaded with 'load' function.

_my_actions.groovy:_
```groovy
action name: 'print_uptime', closure: {
    def result = shell 'uptime'
    info "$node.id uptime: ${result.output.trim()}"
}

action name: 'aptInstall', closure: { params ->
    info "installing package $params.name"
    if (params.updateCache) { 
        shell user: 'root', command: 'apt update' 
    }
    shell user: 'root', command: "apt install $params.name -y"
}
```
_provision.groovy:_
```groovy
load 'my_actions.groovy'

// define an inline docker inventory with a single node
def inventory = inlineDockerInventory { 
    node(id: "node-x") {
        image    = 'infrastructor/ubuntu-sshd'
        username = 'devops'
        password = 'devops'
    }
}

// run a provisioning plan
inventory.provision {
    task name: 'example', actions: {
        // the custom actions are avalable in the node execution context
        print_uptime() 
        aptInstall name: 'tmux', updateCache: true
    }
}

inventory.shutdown()
```