# Build and Test

To build and testing application in docker, go to dockerfile folder and run:
```
docker build --file test.Dockerfile . -t app-test
```

# Run

To run apllication in docker, go to dockerfile folder and build image by running:
```
docker build --file run.Dockerfile . -t app-run
```
Then run this image:
```
docker run app-run -it
```

