The go-remote-runner-wrapper `runner` package provides task execution functionality.

## Executor
To be able to execute commands with go-remote-runner-wrapper, 
the wrapper's runner package provides the `Execute` function.

The `Execute` function is defined as 
```
func Execute(pluginVersion string, buildDate string, run runFn)
```
and is the main method that should be called in main.go from projects that use the go-remote-runner-wrapper.

Its job is to deserialize the task input properties, execute the `run` function 
(this is what the developers should provide in projects that use the wrapper), and serialize the
execution result.

## Run function
The run function is of type `runFn` and it's where the task logic should be defined.
```
type runFn func(task.InputContext) (map[string]interface{}, error)
```
The input is `task.InputContext` which are input properties of the CIs that extend the
`xlrelease.ContainerTask` defined in the plugin's synthetic.xml.

After executing the task logic, the return type of execution result should be of type map[string]interface{}.
The `runFn` returns the execution result as a key-value map or an error. 
The wrapper has some helper methods in the `command` package to help create the execution result map.

- To create execution result map from a raw json map, the `MakeSuccessCommandExecutionResultMap` function can be used.
    ```
    func MakeSuccessCommandExecutionResultMap(resultField string, result json.RawMessage) map[string]interface{}
    ```
- To create execution result map from a string, the `MakeSuccessSecureCommandExecutionResultMap` function can be used.
    ```
    func MakeSuccessSecureCommandExecutionResultMap(resultField string, result string) map[string]interface{}
    ```
- To create execution result map from an execution error, the `MakeFailCommandExecutionResultMap` function can be used.
    ```
    func MakeFailCommandExecutionResultMap(err error) map[string]interface{}
    ```
