Welcome to the splunk-elements-integration wiki!



## WithSecure API	

[WithSecure API documentation](https://connect.withsecure.com/api-reference/elements#get-/organizations/v1/organizations)

 ### Connect
 Sample code below provides way to connect to WithSecure API using
OAuth2 authorization with Client ID, Client Secret and token. Function
returns our organization ID (important for next step).

```
base_url = #your API base url
client_id = #your client ID
client_secret #your client Secret
token_url = base_url + 'as/token.oauth2'

#connect to API and get token
client = BackendApplicationClient(client_id=client_id)
oauth = OAuth2Session(client=client)
token = oauth.fetch_token(token_url=token_url, client_id=client_id, client_secret=client_secret)
token = token["access_token"]
print('Token: ', token)

#harvest security events using token
api_endpoint = base_url + 'whoami/v1/whoami'
headers = {'Authorization': f'Bearer {token}'}
response = requests.get(api_endpoint, headers=headers)
if response.status_code == 200:
    data = response.json()
    print("Organizarion id: ", data['organizationId'], "\n")
else:
    print('Token Request Failed:', response.text)
```
 ### Harvest security events
 Sample code below provides way to harvest security events from
WithSecure API. This request requires us to provide:

Headers:
- OAuth2 token

Params:
- Organization ID (from previous step)
- Engine (for ex. engine=”edr”)
- Timestamp(for ex. serverTimestampStart="2022-08-01T00:00:00Z")


```
base_url = #your API base url
api_endpoint = base_url + 'security-events/v1/security-events'
organizationId = #organization ID generated previously
token = #token generated previously

parameters = {"organizationId": organizationId, "engine": "edr", "serverTimestampStart": "2022-08-01T00:00:00Z"}
headers = {'Authorization': f'Bearer {token}'}
response = requests.get(api_endpoint, headers=headers, params=parameters)
j = 1

if response.status_code == 200:
    data = response.json()
    for i in data['items']:
        print("Event ", j, ": ", i)
        j+=1
else:
    print('Token Request Failed:', response.text)
```
## APP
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

### Datapaths
[Splunk Datapaths documentation](https://docs.splunk.com/Documentation/Phantom/4.10.3/PlaybookAPI/Datapaths)

A datapath is a series of names, keywords, attributes, and wildcards that describe the path to the element in the JSON schema to be able to access orretrieve that element's value from associated action results, custom function results, or artifacts. Our app stores security events in action_result in result_data list, and then passes it to artifacts
```
for i in response['items']:
    action_result.add_data(i)
```
![WithSecure – Splunk APP Workflow](https://media.discordapp.net/attachments/542453733070602261/1133464547890577459/grafika_splunk.png?width=1091&height=627 "WithSecure – Splunk APP Workflow")

## Labels
[Splunk labels documentation](https://docs.splunk.com/Documentation/SOAR/current/Admin/Label)

Splunk SOAR (Cloud) ships with one label defined: events. More labels can be
added to suit your workflow or organizational needs. Labels can have additional
custom fields.
### 	Usage
Labels are required for playbook automatization. For example, when our app inserts new artifacts into label “events” – splunk automatically runs playbook on those events – but 
ONLY IF THESE TWO REQUIREMENTS ARE MET:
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
Sample code creates new container with given params.

```
container = {'name': 'WithSecure - security events', 'label': 'events',
'container_type': 'default', 'artifacts': artifacts}
success, message, container_id = self.save_container(container)
print(success, "| Message : ", message)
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

```
artifacts = []
k = 1
for i in response['items']:
    severity = i['severity']
    artifacts.append({"name": 'Event '+str(k), "label": "event", "severity": severity, 'artifact_type': 'event ', "data": i, "cef": i})
    k+=1
```

## Playbooks

### When and how is playbook launched? 

Playbook is typically triggered in response to a security event or incident such like:

- Rule-Based Triggers: Playbooks can be triggered based on predefined rules or conditions. These rules can be created using different criteria, such as specific event types, alert thresholds, or specific field values in the event data.

- Manual Invocation: Playbooks can also be manually triggered by security analysts or incident responders from within the Splunk SOAR platform. This allows them to initiate a playbook when they identify a potential security incident or when a specific action needs to be taken.

- Integration Triggers: Playbooks can be triggered by integrations with other security tools and systems. For example, a SIEM (Security Information and Event Management) tool might send an alert to Splunk SOAR, which can then trigger a playbook to automate further investigation or response actions.


### Is it possible to use the playbook to load events?

You can use playbook to load events. You can manually trigger it from within Splunk SOAR or set up automatic triggering based on specific conditions or events. 

### If we can't load events using the playbook, how else can we load events (assuming it should happen automatically)?

- Integrations - You can configure the integration to automatically send events to Splunk SOAR in real-time
- Data collectors - data collectors can monitor specific folders, communication channels, APIs, or network protocols to regularly retrieve new events.
- Deploy Splunk forwarders or agents on your event sources to automatically forward events to Splunk SOAR. Forwarders can be installed on servers, endpoints, or network devices to capture and transmit events to the central Splunk SOAR instance
- You can set up scheduled imports in Splunk SOAR to regularly fetch and load events from predefined locations or data repositories