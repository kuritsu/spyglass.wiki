# Spyglass: Magnifying the status of almost everything

## Concepts

### Target
Target of a monitoring operation.

Fields:
- Id (in the form /Parent1/Parent2/TargetAlias)
- Description: Description of the target
- Url: URL of the target 
- View: Displays the target status
  - ImageBig (url)
  - ImageSmall (url)
  - ColorBig (if ImageBig defined, ignored)
  - ColorSmall (If ImageSecondary defined, ignored)
- Status (0 - 100, 0 displays as red, 1-99 yellow, 100 green)
- StatusDescription (String)
- Critical (boolean/yes, no): Indicates that it will set its parent's status to 0 if it is not in 100.
- Monitor (Gets the status of the target, when using a pull strategy, optional)
  - MonitorId (Id of the monitor)
  - Params (Monitor parameters)
    - ParamName: Value
    - ParamName: "${secret:secretName}"

### Monitor
Monitors a target. Returns a value from 0 to 100.

Fields:
- Id: Monitor Id
- Type: Docker (docker run container), K8S (k8s run container), Serverless (for AWS Lambdas and Azure Functions), Shell (for local shell command)
- Schedule: Frequency described in Cron format. (Default: */1 * * * * - every minute)
- Definition: Monitor definition, depending on the type.
  - (Docker, K8S) Image: Image name
  - (Docker, K8S) Entrypoint: Entry point
  - (Docker, K8S) Env: List of environment variables
    - ParamName: Value
    - ParamName: "${param}"
  - (Serverless, AWS) LambdaArn: ARN of lambda function
    - Event: Full JSON of the event info to pass to the function.
  - (Serverless, Azure) AzureFunc: URL of azure function
    - Body: Full JSON of the body to pass to the function.
  - (Shell) Command: Full command to run in the default shell.
  - (Shell) Env: List of environment variables to pass to the shell command.
    - ParamName: Value
    - ParamName: "${param}"

### Permissions

By default, all resources created get as Readers and Writers (user group list) the user group of the owner user.
This can be changed at creation time, specifying Readers and Writers list on the resource definition.

### User

A single user on the system. Once created, a user group named after the user is created as well.

Fields:
- UserEmail: Serves as email and user account ID.
- FullName

### User groups

A user group is created by a user, which also it can change the list of Writers (User groups always has "All" as Readers, everyone can read)
A user can add/remove other users (except the owner) or user groups to a user group.

Fields:
- Name
- Users: List of users belonging to the group

