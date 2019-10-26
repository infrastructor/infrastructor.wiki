Infrastructor supports encryption and decryption of files. This can be useful in case you want to keep sensitive information in the same source control repository where provisioning scripts are stored.

There are 2 types of encryption:
- [FULL](#full-encryption) - encryption of an entire file content.
- [PART](#partial-encryption) - partial encryption of a file.

Infrastructor utilize AES algorithm (128 bits key) + Base64 encoding. 

### Full encryption
To encrypt a file (binary or text one) Infrastructor CLI can be used:

```shell
$ infrastructor encrypt --file mysecrets.properties --mode FULL
Encryption password: 
```
An encryption password will be asked. After execution mysecrets.property will be replaced with an encrypted one.

A short parameters form can also be used:
```shell 
$ infrastructor encrypt -f mysecrets.properties
Encryption password:
```
FULL mode is default one. See [command line interface reference](https://github.com/infrastructor/infrastructor/wiki/Command-Line-Interface) for more details.

To decrypt a file back:
```shell
$ infrastructor decrypt --file mysecrets.properties --mode FULL
Decryption password: 
```
A short parameters form can also be used:
```shell
$ infrastructor decrypt -f mysecrets.properties
Decryption password: 
```

### Partial encryption
Partial encryption is a way to have only specified parts of a text file to be encrypted. Infrastructor utilize Groovy's [SimpleTemplateEngine](http://docs.groovy-lang.org/latest/html/api/groovy/text/SimpleTemplateEngine.html) to do encryption and decryption by providing _encrypt_ and _decrypt_ functions.

Let's say we have a properties file with a password we want to encrypt:
```
db.user=myservice
dd.password=myservicesecret
```

To do an initial encryption replace _myservicesecret_ with the _encrypt_ function call:
```groovy
db.user=myservice
dd.password=${encrypt('myservicesecret')}
```

Then encrypt the file with a password (let's use 'secret' as an example):
```shell
$ infrastructor encrypt -f myservice.properties -m PART
Encryption password: 
```

As result the myservice.properties file will be replaced with a partially encrypted one:
```
db.user=myservice
db.password=${decrypt('2M8KHqKY78X4MuDq8JX8Gw==')}
```

To decrypt it back:
```shell
$ infrastructor decrypt -f myservice.properties -m PART
Decryption password:
```

### Encryption supported actions
There are 2 actions which currently support encrypted files:
- [upload](../Action-Reference#upload) - only FULLy encrypted files are supported
- [template](../Action-Reference#template) - both types (FULL, PART) of encryption is supported

An example of the **upload** action:
```groovy
inlineInventory {
   // some nodes declaration here
}.provision {
   task name: 'example', actions: {
      upload {
         source = 'resources/encrypted.properties'
         target = '/etc/myservice.conf'
         // assuming a secret is provided with CLI (-v DECRYPTION_KEY="...")
         decryptionKey = DECRYPTION_KEY 
      }  
   }
}
```

An example of the **template** action:
```groovy
inlineInventory {
   // some nodes declaration here
}.provision {
   task name: 'example', actions: {
      template {
         source = 'resources/encrypted.properties'
         target = '/etc/myservice.conf'
         bindings = [:] // additional properties here
         // assuming a secret is provided with CLI (-v DECRYPTION_KEY="...")
         decryptionKey = DECRYPTION_KEY 
         decryptionMode = PART // or FULL
      }  
   }
}
```






