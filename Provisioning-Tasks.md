Provisioning tasks define a list of action to run on specific set of hosts. We can define as many tasks as we want:
```groovy
inlineInventory {
  ...
}.provision {
  task {
    // some actions here
  }

  task {
    // some actions here
  }

  task {
    // some actions here
  }
}
```

#### Attributes
Task element can have following attributes:

| Attribute | Type    | Optional | Default Value  | Description                                                          |
| --------- | ------- | -------- | -------------- | -------------------------------------------------------------------- |
| name      | String  | yes      | 'unnamed task' | a human readable name of the task                                    |
| filter    | Closure | yes      | { true }       | a filtering expression to specify a subset of node to run actions on |
| parallel  | Integer | yes      | 1              | a number of nodes the task can be run on at the same time            |

#### Node filtering expression
With the node filtering expression (NFE) we can define where to run the task. NFE is a closure which operates with string representation of the node tags.
It is possible to use logical operators in such expressions. Here are some examples:

```groovy
inlineInventory {
  node id: 'node_A', host: '...', username: '...', keyfile: '...', tags: [web: true, priority: 1]
  node id: 'node_B', host: '...', username: '...', keyfile: '...', tags: [web: true, priority: 2]
  node id: 'node_C', host: '...', username: '...', keyfile: '...', tags: [db: true, priority: 1]
  node id: 'node_D', host: '...', username: '...', keyfile: '...', tags: [db: true, priority: 2]
  node id: 'node_E', host: '...', username: '...', keyfile: '...', tags: [service: true, priority: 1]
  node id: 'node_F', host: '...', username: '...', keyfile: '...', tags: [service: true, priority: 2]
}.provision {
  task (filter: {'web:true'}) { 
    // this task will be run on node_A and node_B 
  }
  task (filter: {'web:true' || 'db:true'}) { 
    // this task will be run on node_A, node_B, node_C, node_D 
  }
  task (filter: {'db:true' && !'priority:2'}) { 
    // this task will be run on node_C only
  }
  task (filter: { !('service:true' && 'priority:2') }) { 
    // this task will be run on all nodes but node_F 
  }
}
```