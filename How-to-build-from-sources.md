### Prerequisites
* Oracle JDK 1.8.x 
* Docker 17.03-ce or higher
* Clone the repository:
```
git clone git@github.com:infrastructor/infrastructor.git
```

### Build the project
Go to the infrastructor folder and run the gradle wrapper:
```
./gradlew clean build
```

#### fast build
To omit tests execution use `-x test` parameter:
```
./gradlew clean build -x test
```

#### enable AWS test (experimental, requires AWS resource ids change)
By default AWS tests are disabled. To enable them you need to provide AWS access id, AWS secret access key and AWS region (eu-central-1 as an example):
```
./gradlew clean build -PtestAws=true \
-PawsAccessKeyId="***" \
-PawsAccessSecretKey="***" \
-PawsRegion="eu-central-1" 
```

