# Postman test Action
The following action runs postman tests using a action from the github marketplace named "matt-ball/newman-action@master". The custom action conflicts with ubuntu latest(20.0.4), That is why  ubuntu-18.04 is used.
<pre>

name: Docker Image CI

on:
  push:
    branches: [ master ]
  pull_request:
    branches: [ master ]

jobs:
  build:

    runs-on: ubuntu-18.04

    steps:
    - uses: actions/checkout@v2
    - name: Build the Docker image
      run: docker build -t markusxpertek/advisorapi:latest . --build-arg Nuget_PasswordArg=${{secrets.NUGET_CUSTOMFEEDPASSWORD}} --file Dockerfile --tag my-image-name:$(date +%s)

  newman:
    needs: build
    runs-on: ubuntu-latest
    steps:
        - uses: actions/checkout@master
        - uses: matt-ball/newman-action@master
          with:
            collection: Postman/AddvisorApi.postman_collection.json
            environment: Postman/MyWorkspace.postman_globals.json


</pre>