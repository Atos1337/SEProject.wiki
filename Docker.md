# Build and Test

To build and testing application in docker run from project root:
```
docker build --file test.Dockerfile . -t app-test
```

# Run

To run apllication in docker build image by running from project root:
```
docker build --file run.Dockerfile . -t app-run
```
Then run this image:
```
docker run -p 127.0.0.1:8080:8080 app-run -it
```

