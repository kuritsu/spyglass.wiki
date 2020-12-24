# Spyglass: Magnifying the status of almost everything

## Concepts

### Target
Target of a monitoring operation.

Fields
- Alias (in the form /Parent1/Parent2/TargetAlias)
- Description: Description of the target
- Url: URL of the target 
- View (Displays the target status)
  - Image primary (url)
  - Image secondary (url)
  - Color primary (if Image primary defined, ignored)
  - Color secondary (If Image secondary defined, ignored)
  - Display: Percent, GreenRed
- Status (0 - 100)
- Critical (boolean/yes, no)
- StatusDescription (String)
- Monitor (Gets the status of the target, when using a pull strategy)
  - MonitorId (Id of the monitor)
  - Params (Monitor parameters)
    - ParamName: Value
    - ParamName: "${secret:secretName}"

### Monitor
Monitors a target. Returns a value from 0 to 100.

Fields
- Type: DockerRun (docker run container), KubeRun (k8s run container), Serverless (for AWS Lambdas and Azure Functions), Shell (for local shell command)
- Cron: Frequency described in Cron format. (Default: */1 * * * * - every minute)
- Definition: Monitor definition, depending on the type.
  - (DockerRun, KubeRun) Image: Image name
  - (DockerRun, KubeRun) Entrypoint: Entry point
  - (DockerRun, KubeRun) Env: List of environment variables
    - ParamName: Value
    - ParamName: "${param}"
  - (Serverless, AWS) LambdaArn: ARN of lambda function
    - Event: Full JSON of the event info to pass to the function.
  - (Serverless, Azure) AzureFunc: URL of azure function
    - Body: Full JSON of the body to pass to the function.
  - (Shell): Command: Full command to run in the default shell.
  - (Shell): Env: List of environment variables to pass to the shell command.
    - ParamName: Value
    - ParamName: "${param}"


### Permissions

By default, all resources created inherit as Readers and Writers (user group list), the user group defined by the created by user.
This can be changed at creation time, specifying Readers and Writers list on the resource definition.

### User

A single user on the system. Once created, a user group named after the user is created as well.

### User groups

A user group is created by a user, which also it can change the list of Writers (User groups get All as Readers, everyone can read)
A user can add/remove other users (except the owner) or user groups to a user group.



