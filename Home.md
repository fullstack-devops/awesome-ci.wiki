Welcome to the awesome-ci wiki!

or your CI Pipeline

- [GitHub Actions](examples/GitHub_Actions.md)
- Jenkins Pipeline (coming soon)
- GitLab CI (coming soon)

### Supported commands

To Print all available by calling `awesome-ci -help` 

### Requiered and optional environment variables

List of all environmental variables used per CI tool.

**GitHub Actions**
| Environment variable      | Description                                                     | requiered |
| ------------------------- | --------------------------------------------------------------- |:---------:|
| `GITHUB_API_URL`          | Returns the API URL. (Already set in runner)                    | true      |
| `GITHUB_REPOSITORY`       | The owner and repository name. (Already set in runner)          | true      |
| `GITHUB_TOKEN`            | Must provided in workflow as `env:` (see examples)              | true      |
| `GIT_DEFAULT_BRANCH_NAME` | overrides the default branch name (default: `main`)             | false     |

**Jenkins Pipeline**
| Environment variable      | Description                                                     | requiered |
| ------------------------- | --------------------------------------------------------------- |:---------:|
| `JENKINS_URL`             | Returns the URL of your Jenkins instance. (Already set)         | true      |
| `GIT_URL`                 | Will only be set by using the GitHub Plugin.                    | true      |
| `GITHUB_TOKEN`            | Must provided in pipeling as `env.GITHUB_TOKEN` (see examples)  | true      |
| `GIT_DEFAULT_BRANCH_NAME` | overrides the default branch name (default: `main`)             | false     |
 > To see your Jenkins environment variables go to: `${YOUR_JENKINS_HOST}/env-vars.html`
