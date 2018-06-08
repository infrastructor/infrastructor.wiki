Aws Machine Image Builder helps to create a customized machine image which can be used later to launch an EC2 instance. The image builder launches a temporary EC2 instance (base instance), runs provisioning tasks and then builds an AMI based on it. As a final step the temporary instance can be terminated.  

#### Attributes
| Attribute          | Type    | Optional | Default Value | Description                                             |
| ------------------ | ------- | -------- | ------------- | ------------------------------------------------------- |
| awsAccessKeyId     | String  | no       | null          | AWS access key id                                       |
| awsAccessSecretKey | String  | yes      | null          | AWS access secret key                                   |
| awsRegion          | String  | yes      | null          | AWS region                                              |
| imageName          | String  | yes      | null          | An image name to create                                 |
| usePublicIp        | Boolean | yes      | false         | Use public IP instead of private one                    |
| terminateInstance  | Boolean | yes      | true          | Terminate the base instance after image is ready        |
| recreate           | Boolean | yes      | false         | Recreate an existing image                              |
| waitingCount       | Integer | yes      | 100           | A number of checks for long running operations          |
| waitingDelay       | Integer | yes      | 3000          | A delay between checks for long running operations (ms) |
| node               | Closure | yes      | null          | A base node specification. See an example below         |

##### Example:
```groovy
def imageId = awsMachineImage {

  awsAccessKeyId     = AWS_ACCESS_KEY_ID
  awsAccessSecretKey = AWS_SECRET_ACCESS_KEY
  awsRegion          = 'eu-central-1'

  imageName          = 'my-image'
  recreate           = true
  usePublicIp        = true
  terminateInstance  = true
  
  waitingCount       = 100  
  waitingDelay       = 3000

  node {
    name             = 'dummy'
    imageId          = 'ami-12345678'
    instanceType     = 't2.micro'
    subnetId         = 'subnet-12345678'
    keyName          = 'my_ssh_key'
    securityGroupIds = ['sg-12345678']
    username         = 'ubuntu'
    keyfile          = 'path/to/a/keyfile.pem'
    blockDeviceMapping {
      name                = '/dev/sda1'
      volumeSize          = 16
      volumeType          = 'gp2'
      deleteOnTermination = true
    }
  }

}.build {

  task name: 'install docker', actions: {
    shell user: 'root', command: '''
        curl -Ssl https://get.docker.com | sh
        usermod -aG docker ubuntu
      '''
  }

}

info "IMAGE ID: $imageId"
```

The example above can be run with the Infrastructor CLI:

```
$ infrastructor run -f example.groovy \
-v AWS_ACCESS_KEY_ID=*** \
-v AWS_SECRET_ACCESS_KEY=***
```
