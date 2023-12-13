Welcome to the splunk-elements-integration wiki!



# WithSecure API	

[WithSecure API documentation](https://connect.withsecure.com/api-reference/elements#get-/organizations/v1/organizations)

## Connect

Sample code below provides way to connect to WithSecure API using OAuth2 authorization with Client ID, Client Secret and token. Then we use token to get our organizationId and security events.

### GET_TOKEN
```
base_url = 'your API base url'
client_id = 'your client ID'
client_secret = 'your client Secret'

token_url = base_url + 'as/token.oauth2'
data = {
    "grant_type": "client_credentials",
    "scope": "connect.api.read connect.api.write",
}
response = requests.post(token_url, auth=(client_id, client_secret), data=data)
token = response.json().get("access_token")
```
### GET_ORGANIZATIONID
```
base_url = 'your API base url'
organizationID_url = base_url + 'whoami/v1/whoami'
token = get_token() #from previous code sample

headers = {'Authorization': f'Bearer {token}'}
response = requests.get(organizationID_url, headers=headers)

if response.status_code == 200:
    data = response.json()
    print("Organization id: ", data['organizationId'], "\n")
else:
    print('Token Request Failed:', response.text)
```
### GET_SECURITY_EVENTS
```
base_url = 'your API base url'
events_url = base_url + 'security-events/v1/security-events'
organizationId = get_organizationid() #from previous code sample
token = get_token() #from previous code sample
timestamp = 'persistance timestamp' #minimum value is 2022-08-01T00:00:01Z
engine = "engine of your choice" #leave empty for all events

params = {"organizationId": organizationId, "engine": engine,
                     "persistenceTimestampStart": timestamp}
headers = {'Authorization': f'Bearer {token}'}
response = requests.get(events_url, headers=headers, params=params)

if response.status_code == 200:
    events = response.json().get("items")
    while response.json().get("nextAnchor") is not None:
        params["anchor"] = response.json().get("nextAnchor")
        response = requests.get(events_url, headers=headers, params=params)
        events.extend(response.json().get("items"))
    j = 1
    for i in events:
        print("Event ", j, ": ", i['severity'], i['engine'], i['organization'], i['device'])
        j += 1
else:
    print('Token Request Failed:', response.text)
```
API Request needs:

Headers:
- OAuth2 token

Params:
- Organization ID (from previous step)
- Engine (for ex. engine=”edr”)
- Timestamp(for ex. serverTimestampStart="2022-08-01T00:00:00Z")

## Apps
[Splunk documentation for developing APP](https://docs.splunk.com/Documentation/Phantom/4.10.7/DevelopApps/Overview)
[App wizard tutorial](https://youtu.be/pkteKAfxuoA)

Apps connect Splunk Phantom to third party services and provide actions that
are used by playbooks. The easiest way to develop splunk app is to use App
Wizard. As new apps are added, you are expected to define an asset on which
the app can run an action. Apps are written for a specific product and each
action of an app can indicate a regular expression for a version of the product
that it supports. Action stores data in action_result. Our app uses get events
action to harvest WithSecure security events, and gather them as artifacts in
containers (both terms are explained below). Next two steps should help
understand most important app wizard configurations.

### Actions
Actions are basically functions in our app. Default action provided by Splunk
is named test connectivity, and provides simple way to test if we can
connect to our API endpoint. We can use Splunk templates for action or
create our own. Either way passing action endpoint is required. We can also
set parameters for our action.

### Assets
Assets are useful for providing login and passwords, without the need to
create separate files. Assets also specify the product and version of the
asset. All we need to do is specify required fields while creating app. For us
it’s extremely useful, since we need to provide client ID and client Secret.
We can also pass our with secure base URL, which will be used later with
action endpoints.

Assets also provide status functionality. It allows us to pass information between each action run. We can use it to update pooling timestamp, or save container ID.

### Datapaths
[Splunk Datapaths documentation](https://docs.splunk.com/Documentation/Phantom/4.10.3/PlaybookAPI/Datapaths)

A datapath is a series of names, keywords, attributes, and wildcards that describe the path to the element in the JSON schema to be able to access or retrieve that element's value from associated action results, custom function results, or artifacts. Our app stores security events in action_result in result_data list, and then passes it to artifacts
```
for i in response['items']:
    action_result.add_data(i)
summary = action_result.update_summary({'Completed': True, 'organizationID': organizationId})
summary['num_data'] = len(action_result.get_data())
```
![WithSecure – Splunk APP Workflow](https://cdn.discordapp.com/attachments/542453733070602261/1164879034350587984/with_secure_integration.png "WithSecure – Splunk APP Workflow")


## Labels
[Splunk labels documentation](https://docs.splunk.com/Documentation/SOAR/current/Admin/Label)

Splunk SOAR (Cloud) ships with one label defined: events. More labels can be
added to suit your workflow or organizational needs. Labels can have additional
custom fields.

### Usage
Labels are required for playbook automatization. For example, when our app inserts new artifacts into label “events” – splunk automatically runs playbook on those events – but only if these two requirements are met:
- Playbook is set to active
- Playbook label is set to events

## Containers
[Splunk Containers documentation](https://docs.splunk.com/Documentation/Phantom/4.10.3/PlaybookAPI/Containers)

Containers are the top-level data structure that Splunk SOAR (Cloud) playbook
APIs operate on. Every container is a structured JSON object which can nest
more arbitrary JSON objects, that represent artifacts. A container is the top-
level object against which automation is run.

### Required fields
- name – container name
- label – container label
- container_type – default or case (later on the default container can be turned into case)
- artifacts – list of artifacts

### Sample code
Creates new container with given params, and new artifacts, 'events' is a list with an security events API call.

```
artifacts = []
if events is not None:
    for i in events:
        severity = i['severity']
        artifacts.append({"name": 'Event name',  "label": "event",  "severity": severity, 'artifact_type': 'event ', "data": i, "cef": i})
container = {'name': 'WithSecure - security event', 'label': 'events', 'container_type': 'default', 'artifacts': artifacts}
success, message, container_id = self.save_container(container)
print(success, "M: ", message)
```

## Artifacts
[Splunk Artifacts documentation](https://docs.splunk.com/Documentation/Phantom/4.10.3/PlaybookAPI/Artifacts)

Artifacts are JSON objects that are stored in a container. Artifacts are objects
that are associated with a container and serve as corroboration or evidence
related to the container. It contains Common Event Format (CEF) body and raw
data body to store elements that can be accessed by Splunk Phantom
playbooks

### Required fields
- name – artifact name
- label – artifact label
- severity – default values are: low, medium or high, but admin can add new options in administration settings.
- artifact_type - The type of the artifact, such as host or network
- data – raw data
- cef – cef (common event format) representation of raw data

### Sample code 
Adds new artifacts to already existing container, 'events' is a list with an security events API call.

```
artifacts = []
container_id = #your container id
if events is not None:
    for i in events:
        severity = i['severity']
        artifacts.append({"name": 'Event name',  "label": severity,  "severity": severity,
                    'artifact_type': 'event ', "data": i, "cef": i, "container_id": container_id, "run_automation": True,})
if len(artifacts) >= 1:
    success, message, id_list = self.save_artifacts(artifacts)
```

## Polling

### 

To poll security events, we use Ingest asset. It allows us to set timeframe, or exact pooling schedule. Asset contains information like base URL, client ID and client secret in params, and timestamp and container ID in asset status.

When new asset for our app is created, it fetches all security events into newly created container, and sets the new container ID and timestamp in asset status. Now whenever pooling is called on this asset, it uses timestamp from previous run to fetch security events and again updates timestamp from latest event.

We also implemented SPLUNK on_duplicate functionality, which allows us to detect if security event is already stored in the container, and if so, we igonre it.

## Playbooks

Playbooks are Python scripts that execute various actions in response to an incident. As new data enters the system, enabled playbooks run on new containers in a specified order. Configure playbooks to act on containers with a specific label. Active playbooks run in real-time as new containers are imported into the system or existing open containers are updated with new artifacts. Playbooks don't automatically run if a container is in the 
closed state. However, new artifacts can continue to be added to the container and users can still run actions or playbooks on them manually.

### WithSecure playbooks
![WithSecure – Splunk Playbooks](https://cdn.discordapp.com/attachments/542453733070602261/1164879047654899742/with_secure_playbooks.png "WithSecure – Splunk Playbooks")

Isolate playbook workflow
- New artifact (security event) is saved in container.
- Because of the same label on container and playbook - playbook executes
- Firstly our playbook checks, if artifact severity is critical
- If it is, then playbook runs the isolate action
- Isolate action gets the device ID of security event
- It gets device status and all device operations
- Acion checks if device status is not isolated and if there is no isolate operation queued
- If both are True, then we send the isolation operation to the API
- Action returns device id and if the isolation operation was requested

### Playbook editor versus classic playbook editor
[Splunk playbooks](https://docs.splunk.com/Documentation/SOAR/current/Playbook/VPEdifferences)

Main difference between playbook editor and classic playbook editor is layout. Also playbook editor allows to create either automation or input type playbooks. Other features like filters or sample code is similar.

## Overall Splunk - WithSecure integration workflow
![WithSecure – Splunk Integration Workflow](https://cdn.discordapp.com/attachments/542453733070602261/1164879014930960384/with_Secure_workflow.png "WithSecure – Splunk Integration Workflow")

## Release Splunk SOAR apps
[Release and maintain Splunk apps](https://dev.splunk.com/enterprise/docs/releaseapps/splunkbase/)

[Splunk SOAR Connectors](https://github.com/splunk-soar-connectors)

[Splunk SOAR On-prem Apps on Splunkbase](https://splunkbase.splunk.com/apps?filters=product%3Asoar%2Fproduct_types%3Asoar\&page=7)

[**CONTRIBUTING**](https://github.com/splunk-soar-connectors/.github/blob/main/.github/CONTRIBUTING.md)

1. Create a new[ **issue**](https://github.com/splunk-soar-connectors/.github/issues/new?assignees=\&labels=\&template=new_repo_request.md\&title=) in our `.github` [**repo**](https://github.com/splunk-soar-connectors/.github) to request a new repository to be created for your app. Sample issue:

\*\*Name of the app\*\*

The name of app your are contributing. Please ensure the app name follows our \[[naming convention](https://github.com/splunk-soar-connectors/.github/blob/main/.github/CONVENTIONS.md)].

\*\*Integration\*\*

The technology that your app integrates with.

\*\*About\*\*

Description of what the app does.

2. [Fork](https://guides.github.com/activities/forking/) the project.

3. Install[ **pre-commit**](https://pre-commit.com/#install) on your system, if not already installed, and then run `pre-commit install` while inside the app repo. _Note: This step is not required, but strongly recommended! It will allow you to catch issues before even pushing any code._

4. Create a branch (following our[ Conventions](https://github.com/splunk-soar-connectors/.github/blob/main/.github/CONVENTIONS.md)).

5. Push your app code to the branch you created.

6. Thoroughly test your code for the new App. See the[ Automated Checks](https://github.com/splunk-soar-connectors/.github/blob/main/.github/CONTRIBUTING.md#automated-checks) section for information about basic automated checks we provide for all apps. commit. [Example of Static Tests results](https://drive.google.com/file/d/1ZhG5dvL2KxNfVCY9INX-yW9tvWe5THxX/view)

7. Add your name to the contributors list in the app JSON\![ Example](https://github.com/phantomcyber/phantom-apps/pull/488/commits/a02e345ce48e56bcb8711d1c5c4e40dd6e62fd11?diff=split\&w=1)

8. Perform a[ pull request](https://help.github.com/articles/using-pull-requests/) to the `next` branch of the app repo. Please ensure your pull request adheres to the guidelines mentioned in[ PULL REQUEST TEMPLATE](https://github.com/splunk-soar-connectors/.github/blob/main/.github/pull_request_template.md).

[**Conventions** ](https://github.com/splunk-soar-connectors/.github/blob/main/.github/CONVENTIONS.md)


## Code and Style<a id="code-and-style"></a>

The SOAR Apps team utilizes Python for its Apps. Consequently, we have standardized on[ PEP8](https://www.python.org/dev/peps/pep-0008/) style. Additionally, as part of our automated checks, we run the[ Flake8](http://flake8.pycqa.org/en/latest/) and[ isort](https://pycqa.github.io/isort/) linters. The linting configuration used for our apps can be found[ here](https://github.com/phantomcyber/dev-cicd-tools/blob/main/lint-configs/tox.ini).

We would ask that you follow these guidelines when developing your App to ensure consistency without our platform.


## App Naming Convention<a id="app-naming-convention"></a>

Our app repositories are named after the technologies they integrate in lowercase. For example, the repository for our[ AWS Lambda](https://docs.aws.amazon.com/lambda/latest/dg/welcome.html) app has the name "awslambda" (in lower case). If you were going to create a new App for "Awesome API" then you would[ request](https://github.com/splunk-soar-connectors/.github/issues/new?assignees=\&labels=\&template=new_repo_request.md\&title=) that a new repo be created under the name `awesomeapi`. Please feel free to look around in the organization to acquaint yourself with this pattern.

[**Automated Checks**](https://github.com/splunk-soar-connectors/.github/blob/main/.github/CONTRIBUTING.md#automated-checks)

By default we provide various automated checks you can leverage to test your changes automatically. These checks will be run whenever you push new commits to your pull request branch. The overall pass/fail result will appear as a green checkmark or red "x" to the right of commit in the pull request page. To view the detailed report you can do **ANY** of the following:

- Click the checkmark or "x" and then click the "Details" link. **OR**

- Click the "Checks" tab at the top of the pull request. **OR**

- Click the "Details" link next to the list of checks that shows up at the bottom of the pull request. If the tests passed, this list will be hidden, so you will first need to click the "Show all checks" link.

Currently, some our automated checks are internal to Splunk and their details cannot be publicly viewed. The details for the following checks _can_ be publicly accessed.

- **Linting** -[ Flake8](http://flake8.pycqa.org/en/latest/) and[ isort](https://pycqa.github.io/isort/) to ensure common Python coding standards are maintained.

- **Semgrep** - a[ static analysis tool](https://semgrep.dev/) to find potential vulnerabilitilies in app code.

- **Static Tests** - common test suites that we run for each app repo. The "Details" link of this check will be a Google Drive link to the test results. A comment will also be posted in the PR with the same link by `phantom-apps-bot`. After doing any of the above, the results will be under the "Test pull request" section in the log that shows up. If the overall result was a failure this section will automatically be open and scrolled to the bottom of the report. Otherwise, clicking on "Test pull request" will open up the report. Example - [**Static Test results for commit made by splunk-soar-connectors-bot** ](https://github.com/splunk-soar-connectors/sekoiaio/pull/2#issuecomment-1775324493)

[phantomcyber github organization](https://github.com/phantomcyber)
