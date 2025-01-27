# Developer stuff

## Assumptions

For python, it's assumed you are working from a Python 3.7+ virtual environment.

```shell script
python3 -m venv venv
source venv/bin/activate
```

For Java you should have JDK 9+ installed (https://adoptium.net/).



## Building

### Generate proto files

Install tools:
```shell script
pip install grpcio-tools
```

Generate protos:
```shell script
python -m grpc_tools.protoc -Ithird_party/api-common-protos-0.1.0 -Iproto --python_out=python --pyi_out=python --grpc_python_out=python proto/mtap/api/v1/*.proto
```

### Do this when grpcio-tools in the \[build-system\].requires is updated

Check the bundled protobuf version:
```
pip install --upgrade grpcio-tools==[version]
python -m grpc_tools.protoc --version
```

It will output something like ``libprotoc 27.2``.

Then in ``pyproject.toml`` update the \[project\].dependencies block:
```toml
dependencies = [
    ...
    "protobuf>=5.27.2",
    ...
```

### Building a python distributable

Install build:
```shell script
pip install build 
```

Build distributables:
```shell script
python -m build
```

### Building the Java Framework

```shell script
cd java
./gradlew build shadowJar
```

### Building the Go HTTP API Gateway distributables
First time setup, follow the instructions for 
[gRPC Gateway](https://github.com/grpc-ecosystem/grpc-gateway) requirements.

Build stuff:
```shell script
cd go
make proto release
```

### Installing the Go API Gateway

```shell script
cd go
go install mtap-gateway/mtap-gateway.go 
```

## Testing

## Running Python unit tests

The python unit tests run using the version of MTAP installed to the site-packages: 

```shell script
pip install .[tests]
pytest python/tests
```

## Running the Java unit tests

```shell script
cd java
./gradlew test
```

## Running integration tests

First, the go gateway needs to be installed and ``$GOROOT/bin`` needs to be on your ``$PATH`` (https://go.dev/dl/). From 
the root directory:

```shell script
cd go
go install mtap-gateway/mtap-gateway.go
```

Second, the Java framework shadow jar needs to be built. From the root directory:

```shell script
cd java
./gradlew build shadowJar
``` 

If you want to test service discovery via consul, consul needs to be [installed (it is not provided by mtap) and] started. From another terminal:

```shell script
consul agent -dev
```

Now we're ready to run the integration tests, from the root directory:
```shell script
pip install .[tests]
pytest python/tests --consul --integration --gateway
```
