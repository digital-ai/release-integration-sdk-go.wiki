The release-integration-sdk-go `runner` package provides task execution functionality.

## Executor
To be able to execute commands with release-integration-sdk-go, 
the SDK's runner package provides the `Execute` function.

The `Execute` function is defined as 
```
func Execute(pluginVersion string, buildDate string, runner Runner)
```
and is the main method that should be called in main.go from projects that use the release-integration-sdk-go.

Its job is to deserialize the task input properties, execute the `Run` function 
(this is what the developers should provide in projects that use the SDK), and serialize the
execution result.

For example, see [template plugin.](https://github.com/digital-ai/release-integration-template-go)

## Run function
The run function is of type `RunFunction` and it's where the task logic should be defined.
```
type RunFunction func(task.InputContext) *task.Result
```
The input is `task.InputContext` which are input properties of the CIs that extend the
`xlrelease.ContainerTask` defined in the plugin's `type-definitions.yaml` or `synthetic.xml`.

After executing the task logic, the return type of execution result should be of type `task.Result`.
The `RunFunction` returns the execution result as a `task.Result` or an error. 
The SDK has generator functions to create the execution result.

- To create execution result from a raw json:
    ```
    task.NewResult().JsonRaw("outputJson", json.RawMessage("{\"key\": \"value\""))
    ```
- To create execution result from a string:
    ```
    task.NewResult().String("outputString", "hello")
    ```
- To create execution result from an execution error:
    ```
    task.NewResult().Error(errors.New("error"))
    ```
