# Postman test Action
The following action runs postman tests using a action from the github marketplace named "matt-ball/newman-action@master". The custom action conflicts with ubuntu latest(20.0.4), That is why  ubuntu-18.04 is used.
<pre>

name: Newman Test Run
on:
  push:
    branches:
    - master
    - staging
jobs:
  newman:
    runs-on: ubuntu-latest
    steps: 
    - uses: actions/checkout@v2
    # # Build the required docker images into the local docker image repo from this version of the code.
    - run: docker build . -t markusxpertek/advisorapi:latest --build-arg Nuget_PasswordArg=${{secrets.NUGET_CUSTOMFEEDPASSWORD}} --file Dockerfile --tag my-image-name:$(date +%s)
    # # Start the quickstart instance, as it models a fully featured running CreditDataReportSesrvice environment, which is ideal for running Postman tests against.
    - run: docker-compose -v
    - run: docker-compose -f Docker/docker-compose.yml up -d
    - run: sleep 10
    - name: Test_Postman
      uses: matt-ball/newman-action@master
      with:
        collection: Postman/AddvisorApi.postman_collection.json
        environment: Postman/Development.postman_environment.json
    - name: Test
      run: dotnet test --no-re

</pre>