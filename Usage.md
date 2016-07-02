## Global Configuration
1. Go to global configuration page by clicking on **Administration** or navigating directly to (_/admin/admin.html_)
1. Locate and click on **Automate Website** entry at **Integrations** section
1. Click on **Create new Automate Website account configuration**
1. Type in account information and save input

## Project Configuration
1. Create new or open existing project
2. Create new or open existing project build configuration
3. Add **Automate Website** build step to the project build configuration
4. Select account, project and scenarios to execute
5. Save build step configuration

## Configuration Parameter Delegation
### Scenario Execution Context
Any available configuration parameters prefixed with _website.automate.context._ are forwarded to the job execution context, e.g. _website.automate.context.url_.

### Plugin Execution Parameters
| name | description | default |
| website.automate.executionTimeoutSec | Time limit the execution may last in seconds. | 300 |
| website.automate.jobStatusCheckIntervalSec | Time interval between job status checks in seconds. | 30 |


## Project Build Execution
After triggering of the project execution you should be able to find **Automate Website** build step execution information inside the build log:

```
[23:12:13]Step 1/1: Automate Website (33s)
[23:12:14][Step 1/1] Creating jobs for selected scenarios [<scenario id>] ...
[23:12:46][Step 1/1] Checking job statuses ...
[23:12:46][Step 1/1] Jobs execution completed.
[23:12:47][Step 1/1] Wikipedia 2 – Main Page 2 job execution succeeded (https://automate.website/app/job/<scenario id>).
```