# How to debug plugins that use the wrapper
Follow these instructions to be able to run and debug wrapper and plugin projects locally from IntelliJ IDEA.

## Create the input file
Create an input.json file that maps your task properties from synthetic.xml.

For example, if the task is defined in synthetic as
```
<type type="container.HelloTask" extends="xlrelease.ContainerTask">
    <!-- required capabilities required by all of the tasks-->
    <property name="defaultRequiredCapabilities" default="container" required="true" kind="set_of_string" hidden="true" transient="true"/>

    <!-- task UI properties -->
    <property name="iconLocation" default="k8s/kubectl-logo-small.png" hidden="true"/>

    <!-- container image - location of the task logic -->
    <property name="image" required="true" hidden="true" default="@registry.url@/@registry.org@/@project.name@:@project.version@" />
    <property name="registryUrl" required="true" hidden="true" default="@registry.url@" />

    <!-- task properties -->
    <property name="username" kind="string" category="input" />
    <property name="message" kind="string" category="output" />
</type>
```
then input.json should at least contain
```
{
    "task": {
        "type": "container.HelloTask",
        "properties": [
          {
              "name": "username",
              "value": "developer",
              "kind": "STRING",
              "category": "input",
              "password": false
          }
        ]
    }
  }
```

## Create output file
Create an empty output.json file in the location where you want to store the task result.

## IntelliJ run configuration
The wrapper uses INPUT_LOCATION and OUTPUT_LOCATION environment variables as locations to deserialize input and deserialize output. In the plugin project set up IntelliJ run configuration with INPUT_LOCATION and OUTPUT_LOCATION environment variables pointing to input.json and output.json files respectively.

![intellij-run-configuration](https://user-images.githubusercontent.com/58340093/206668104-fdc56f36-8472-4f14-9db7-545bd3e700f3.png)

![intellij-env-variables](https://user-images.githubusercontent.com/58340093/206668162-b76d246c-6914-43e1-b288-d2233b80babc.png)

Just run or debug the project now from the IntelliJ!
