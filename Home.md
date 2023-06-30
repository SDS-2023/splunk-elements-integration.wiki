Welcome to the splunk-elements-integration wiki!

* When and how is playbook launched? 

Playbook is typically triggered in response to a security event or incident such like:

-Rule-Based Triggers: Playbooks can be triggered based on predefined rules or conditions. These rules can be created using different criteria, such as specific event types, alert thresholds, or specific field values in the event data.

-Manual Invocation: Playbooks can also be manually triggered by security analysts or incident responders from within the Splunk SOAR platform. This allows them to initiate a playbook when they identify a potential security incident or when a specific action needs to be taken.

-Integration Triggers: Playbooks can be triggered by integrations with other security tools and systems. For example, a SIEM (Security Information and Event Management) tool might send an alert to Splunk SOAR, which can then trigger a playbook to automate further investigation or response actions.


* Is it possible to use the playbook to load events?

You can use playbook to load events. You can manually trigger it from within Splunk SOAR or set up automatic triggering based on specific conditions or events. 

* If we can't load events using the playbook, how else can we load events (assuming it should happen automatically)?

-Integrations - You can configure the integration to automatically send events to Splunk SOAR in real-time
-Data collectors - data collectors can monitor specific folders, communication channels, APIs, or network protocols to regularly retrieve new events.
-Deploy Splunk forwarders or agents on your event sources to automatically forward events to Splunk SOAR. Forwarders can be installed on servers, endpoints, or network devices to capture and transmit events to the central Splunk SOAR instance
-You can set up scheduled imports in Splunk SOAR to regularly fetch and load events from predefined locations or data repositories