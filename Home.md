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
![WithSecure – Splunk APP Workflow](https://cdn.discordapp.com/attachments/542453733070602261/1148535054952300574/with_secure_integration.png "WithSecure – Splunk APP Workflow")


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

![WithSecure – Splunk APP Polling](https://cdn.discordapp.com/attachments/542453733070602261/1148586573693202554/with_secure_polling.png "WithSecure – Splunk APP Polling")

## Playbooks

Playbooks are Python scripts that execute various actions in response to an incident. As new data enters the system, enabled playbooks run on new containers in a specified order. Configure playbooks to act on containers with a specific label. Active playbooks run in real-time as new containers are imported into the system or existing open containers are updated with new artifacts. Playbooks don't automatically run if a container is in the 
closed state. However, new artifacts can continue to be added to the container and users can still run actions or playbooks on them manually.

### WithSecure playbooks
![WithSecure – Splunk Playbooks](https://cdn.discordapp.com/attachments/542453733070602261/1148534450532143104/with_secure_playbooks.png "WithSecure – Splunk Playbooks")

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
![WithSecure – Splunk Integration Workflow](https://cdn.discordapp.com/attachments/542453733070602261/1148591867357831268/with_Secure_workflow.png "WithSecure – Splunk Integration Workflow")