 # Github Nuget Packages

## Authenticating with a personal access token 

You must use a personal access token with the appropriate scopes to publish and install packages in GitHub Packages. For more information, see "About GitHub Packages." 

  

To authenticate to GitHub Packages with the dotnet command-line interface (CLI), create a nuget.config file in your project directory specifying GitHub Packages as a source under packageSources for the dotnet CLI client. 

- NB. In .net core projects add this config file in the solution folder 

  

## You must replace: 

  

- USERNAME with the name of your user account on GitHub. 

- TOKEN with your personal access token. 

- OWNER with the name of the user or organization account that owns the repository containing your project. 

  

<pre> 

&lt; ?xml version="1.0" encoding="utf-8 &gt; 

&lt; configuration &gt; 

    &lt; packageSources &gt; 

        &lt; clear / &gt; 

        &lt; add key="github" value="https://nuget.pkg.github.com/OWNER/index.json" / &gt; 

    &lt; /packageSources &gt; 

    &lt; packageSourceCredentials &gt; 

        &lt; github &gt; 

            &lt; add key="Username" value="USERNAME" /&gt; 

            &lt; add key="ClearTextPassword" value="TOKEN" /&gt; 

        &lt; /github &gt; 

    &lt; /packageSourceCredentials &gt; 

&lt; /configuration &gt; 

</pre> 

  

# Publishing a package using a nuget.config file 

When publishing, you need to use the same value for OWNER in your csproj file that you use in your nuget.config authentication file. Specify or increment the version number in your .csproj file, then use the dotnet pack command to create a .nuspec file for that version. For more information on creating your package, see "Create and publish a package" in the Microsoft documentation. 

  

## Authenticate to GitHub Packages 

  

1. Create a new project. 

  

- dotnet new console --name OctocatApp 

  

2. Add your project's specific information to your project's file, which ends in .csproj. You must replace: 

  

- OWNER with the name of the user or organization account that owns the repository containing your project. 

- REPOSITORY with the name of the repository containing the package you want to publish. 

- 1.0.0 with the version number of the package. 

<pre> 

&lt;Project Sdk="Microsoft.NET.Sdk"&gt; 

  

  &lt;PropertyGroup/&gt; 

    &lt;OutputType/&gt;Exe&lt;/OutputType/&gt; 

    &lt;TargetFramework/&gt;netcoreapp3.0&lt;/TargetFramework/&gt; 

    &lt;PackageId/&gt;OctocatApp&lt;/PackageId/&gt; 

    &lt;Version/&gt;1.0.0&lt;/Version/&gt; 

    &lt;Authors/&gt;Octocat&lt;/Authors/&gt; 

    &lt;Company/&gt;GitHub&lt;/Company 

    &lt;PackageDescription/&gt;This package adds an Octocat!&lt;/PackageDescription/&gt; 

    &lt;RepositoryUrl/&gt;https://github.com/OWNER/REPOSITORY&lt;/RepositoryUrl/&gt; 

  &lt;/PropertyGroup/&gt; 

  

&lt;/Project/&gt; 

</pre> 

  

3. Package the project. 

  

- dotnet pack --configuration Release  

  

4. Publish the package using the key you specified in the nuget.config file. 

  

- dotnet nuget push "bin/Release/OctocatApp.1.0.0.nupkg" --source "github" 

  

# Installing a package 

Using packages from GitHub in your project is similar to using packages from nuget.org. Add your package dependencies to your .csproj file, specifying the package name and version. For more information on using a .csproj file in your project, see "Working with NuGet packages" in the Microsoft documentation. 

  

1. Authenticate to GitHub Packages. 

  

2. To use a package, add ItemGroup and configure the PackageReference field in the .csproj project file, replacing the OctokittenApp package with your package dependency and 1.0.0 with the version you want to use: 

  

<pre> 

&lt;Project Sdk="Microsoft.NET.Sdk"&gt; 

  

  &lt;PropertyGroup&gt; 

    &lt;OutputType&gt;Exe&lt;/OutputType&gt; 

    &lt;TargetFramework&gt;netcoreapp3.0&lt;/TargetFramework&gt; 

    &lt;PackageId&gt;OctocatApp&lt;/PackageId&gt; 

    &lt;Version&gt;1.0.0&lt;/Version&gt; 

    &lt;Authors&gt;Octocat&lt;/Authors&gt; 

    &lt;Company&gt;GitHub&lt;/Company&gt; 

    &lt;PackageDescription&gt;This package adds an Octocat!&lt;/PackageDescription&gt; 

    &lt;RepositoryUrl&gt;https://github.com/OWNER/REPOSITORY&lt;/RepositoryUrl&gt; 

  &lt;/PropertyGroup&gt; 

  

  &lt;ItemGroup&gt; 

    &lt;PackageReference Include="OctokittenApp" Version="12.0.2" /&gt; 

  &lt;/ItemGroup&gt; 

  

&lt;/Project&gt; 

</pre> 

3. Install the packages with the restore command. 

- dotnet restore 

  

# Installing from docker container 

To install your package from a container and not VS you will need to do the following: 

1. in solution folder add a file named nuget.config 

2. add the following to the file 

<pre> 

&lt;?xml version="1.0" encoding="utf-8"?&gt; 

&lt;configuration&gt; 

  &lt;packageSources&gt; 

    &lt;add key="github" value="https://nuget.pkg.github.com/MarkusXpertek/index.json" /&gt; 

  &lt;/packageSources&gt; 

  &lt;packageSourceCredentials&gt; 

    &lt;github&gt; 

      &lt;add key="Username" value="MarkusXpertek"/&gt; 

      &lt;add key="ClearTextPassword" value="%Nuget_PasswordEnv%"/&gt; 

    &lt;/github&gt; 

  &lt;/packageSourceCredentials&gt; 

&lt;/configuration&gt; 

</pre> 

  

# Docker Build with package and environment variables 

## ENV vs ARG 

- ENV 

ENV is a environment variable and can only be used during run and cannot be set during build. 

- ARG 

ARG can be set during build but not used during run therefore ARG can be used to pass values at Build time and set ENV=ARG in dockerfile during run. 

# Dockerfile 

The following lines sets a ENV value equal to the value of an ARG, and displays there values. These line must be pasted just before "dotnet restore .." is ran. 

  

- ARG Nuget_PasswordArg 

- ENV Nuget_PasswordEnv=$Nuget_PasswordArg 

- RUN echo "ARG $Nuget_PasswordArg, ENV $Nuget_PasswordEnv" 

  

-To access the ENV from the nuget: 

  

<pre> 

&lt;?xml version="1.0" encoding="utf-8"?&gt; 

&lt;configuration&gt; 

  &lt;packageSources&gt; 

    &lt;add key="github" value="https://nuget.pkg.github.com/MarkusXpertek/index.json" /&gt; 

  &lt;/packageSources&gt; 

  &lt;packageSourceCredentials&gt; 

    &lt;github&gt; 

      &lt;add key="Username" value="MarkusXpertek"/&gt; 

      &lt;add key="ClearTextPassword" value="%Nuget_PasswordEnv%"/&gt; 

    &lt;/github&gt; 

  &lt;/packageSourceCredentials&gt; 

&lt;/configuration&gt; 

</pre> 

The ARG value is passed though in the docker build command: 

- docker build . --build-arg Nuget_PasswordArg=value 

  

# Workflow implimentation 

To access your github nuget package from a github action you need to pass the nuget password via environment secret. If you do attempt to save the password whitch is a PAT (personal access token) in your repo as text, github will automatically remove your PAT and access to your package will be denied. 

- Step 1: Create a repo secret on github and save the token to your package there. 

- Step 2: in your Action.yml file Add the following to your build command: 

  - run: docker build. <strong>--build-arg Nuget_PasswordArg=${{secrets.NAMEOFSECRET}}</strong> --file Dockerfile --tag my-image-name:$(date +%s)  

  
# Action with docker-compose
<pre>
# This is a basic workflow to help you get started with Actions

name: CI

# Controls when the action will run. 
on:
  # Triggers the workflow on push or pull request events but only for the master branch
  push:
    branches: [ master ]
  pull_request:
    branches: [ master ]

  # Allows you to run this workflow manually from the Actions tab
  workflow_dispatch:

# A workflow run is made up of one or more jobs that can run sequentially or in parallel
jobs:
  # This workflow contains a single job called "build"
  build:
    # The type of runner that the job will run on
    runs-on: Ubuntu-18.04

    # Steps represent a sequence of tasks that will be executed as part of the job
    steps:
      # Checks-out your repository under $GITHUB_WORKSPACE, so your job can access it
      - uses: actions/checkout@v2
      # # Build the two required docker images into the local docker image repo from this version of the code.
      - run: docker build . -t markusxpertek/advisorapi:latest --build-arg Nuget_PasswordArg=${{secrets.NUGET_CUSTOMFEEDPASSWORD}} --file Dockerfile --tag my-image-name:$(date +%s)
      # # Start the quickstart instance, as it models a fully featured running CreditDataReportSesrvice environment, which is ideal for running Postman tests against.
      - run: docker-compose -v
      - run: docker-compose -f Docker/docker-compose.yml up -d
      
</pre>

 