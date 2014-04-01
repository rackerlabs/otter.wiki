Auto Scale Deployment with Apache Website Process

    Auto Scale Deployment with Apache Website, Introduction (this page)
    Auto Scale Deployment with Apache Website, Part One: Create Master Cloud Server and Install Apache
    Auto Scale Deployment with Apache Website, Part Two: Install Cloud Monitoring Agent and Create Server Image
    Auto Scale Deployment with Apache Website, Part Three: Configure a Load Balancer to use with Auto Scale
    Auto Scale Deployment with Apache Website, Part Four: Configure Auto Scale
    Auto Scale Deployment with Apache Website, Part Five: Configure Cloud Monitoring Checks, Notifications, Notification Plan, and Alarms
    Auto Scale Deployment with Apache Website, Part Six: Test the Deployment

Introduction

Rackspace Auto Scale provides a secure way to dynamically manage your cloud resources in response to load. Your pre-configured Master server image (from which additional cloud servers can be created) and, optionally, load balancer, are added to an Auto Scale scaling group that you configure. The scaling group responds to policies to scale up or down that you configure. The scaling policies can be schedule-based, scaling your group up at a specific time. Or event-based, using Rackspace Cloud Monitoring or a third-party monitoring tool, configured with alarms and checks to trigger a webhook URL to execute the correct policy.

This use case walks you through the steps of creating an Auto Scale deployment with a Rackspace Cloud Server for an Apache Website that is load-balanced by a Rackspace Cloud Load Balancer. The exercise describes all aspects of the deployment, including the required setup before configuring Auto Scale. 

This Auto Scale deployment contains a scaling group with policies configured to scale the group up or down based on the number of requests that the Apache server is processing. If the number of requests being processed exceeds 10 for the duration of 5 minutes, a scale up event will occur, otherwise the number of servers will be scaled down to the configured minimum number of 1.

To configure this deployment you will use a combination of Python-based command line tools, including raxmon, the Cloud Monitoring CLI. You will also use cURL to invoke some of the API calls directly.
Prerequisites

On your workstation make sure that following tools are installed:

Tool
	

Download URL

Nova client
	

To install the Nova client, follow the steps in the Installing Python Nova Client on Linux and Mac OS article.

Cloud Loadbalancing tool
	

(https://github.com/calebgroom/clb)

cURL
	

(http://curl.haxx.se/)

 

Apache HTTP server benchmarking tool
	

http://httpd.apache.org/docs/2.2/programs/ab.html

raxmon
	

To install the cloud monitoring CLI, raxmon, follow the steps in the Getting Started with the Rackspace Monitoring CLI article.
Process

    Create a Cloud Server and install the Apache Server 2 and the Rackspace Cloud Monitoring Agent.
    Create an image of the Cloud Server you created. Auto Scale will use this server image to scale up or down.
    Create a load balancer with the round-robin algorithm and attach the Cloud Server you created as a node.
    Configure the Auto Scale scaling group, as well as the scaling policies for scaling up and down, and the webhooks that are invoked by Cloud Monitoring.
    Create a Cloud Monitoring check for the Cloud Server and create notifications for scaling up and scaling down, and a notification plan.
    Create a Cloud Monitoring Alarm with the check you created, and a notification plan.
    Run a load test using the Apache Benchmarking tool and observe for Auto Scale actions.

Worksheet

As you create the Auto Scale deployment described in this use case scenario you will make several API calls to retrieve different IDs. It is important that you write down each ID as it will be required for subsequent calls. You can use the table below as a guideline for recording the different IDs.

ID Name
	

Description
	

Example Value(s)

INSTANCE_ID / SERVER_ID and password
	

The ID and password associated with the Master Cloud Server.
You can change the password for the server in the Control Panel if need be.
	

d7bb6d61-4126-ac6f-6be6e4b80775 

Password: Autoscale
ENTITY_ID /
MONITORING_ENTITY 	The ID of the entity that Cloud Monitoring is set to monitor. It could be a server or not. It could even not exist. But when Cloud Monitoring is configured to watch something, Monitoring creates its own ENTITY_ID for that thing. (??? I seem to have two of these)	

enilgaeDWf

 

enLueqfVQo

SERVER_IP
	

The IP address of your cloud server. .
(type nova image-list to get) 
	

21.253.67.87
USERNAME	The username of your Cloud account.	newUser

API_KEY
	

The hash that verifies that you can use the API that you are attempting to use. In this deployment, you will use the Cloud Servers, Cloud Monitoring, and Auto Scale APIs. You can find your API_KEY in the Control Panel in the drop down username menu under Settings.
	

a19ae0408aa77ccef1ffc5cbc3026

TENANT_ID / Account
	

The ID associated with your Cloud account.
Can be found in the Control Panel in parenthesis next to your username in the upper right corner.
	

662245

TOKEN_ID
	

The ID of the authentication token you need to make secure API calls.
Returned in the response to a successful authentication request???
Returned when you configure Auto Scale (Part 3) (SAME AS AUTH_TOKEN OR NO?)
	

b71bd22749b782bc3992ace3078e
AUTH_TOKEN	The ID of the authentication token you oeed to make secure API calls.
Returned when you configure Auto Scale (Part 3) (SAME AS TOKEN_ID OR NO?)	^
PUB_KEY	The SSH key that you generate to make secure API calls.
Returned when you configure Auto Scale (Part 3)	

(LINE BREAKS ADDED)

c3NoLXJzYSBBQUFBQjNOemFDMXljMkVBQUFBREFRQUJBQUF

CQVFEdXBoV0Z5L1VCNStQVmVVcUgvUjNJZVdlV0RvdWEzNWFY

endIRnk1SG40REFmYWhBRWQya3hjNDFHQnVIQTllWERrQ1lXWEl

vM3oxQzloOGEzVjZSSU9LaGlYamVRc1BPY2VJemlKZHZoSmhGb

ndJSDNZdUF1VDFGNFJ3T3ZkY3JaUVhKREtZWUQzdmlQVjJGSmx

TaHozcjIvcTFIbDM3VkJVVHZiODNjSmhNTGRacGIyTVNqWndmaHI2

U2hRbnZEVU9DOXFnOFZOMGtMQnkwVTk0U3pYNk1KT1hLMWJW

TFgwT1pMLzdOenJPNHhpem96d2IzaXVTeGZjaTNrcUFmcER1Zk1rU

3NRUG9Cc25KMnRkb1ZNWmtDVUZmNjBkTWNwQjlJeU1OY1JIcHJo

OEFJQk96cDBiY0kyRFE2K1hrcng1UFRzSFNmRmZFRGxNaG1NWW1q

VHggbWFyaWFhYnJhaG1zQFNGT3MtTWFjQm9vay1Qcm8tNy5sb2NhbAo
IMAGE_ID	The ID of the Master server image that you create based on the server that you create. This image is used to create new cloud servers as needed.
Type nova image-list to get. 	b3ca420c-4f97-8444-02a8330d7db0
LOAD_BALANCER_ID	The ID of the load balancer.	

258465
VIP_IP	???	

166.78.45.74
Endpoint for Auto Scale	You use this in API calls to Auto Scale and it is returned when you authenticate. Note the region is given right before "autoscale."	

https://dfw.autoscale.api.rackspacecloud.com/v1.0/Tenant_ID
SG_LINK	???	

a24ff4d3-47cd-8298-e0cb11d21d72
Policy_Down	Information needed to create the scale-down policy.	

    LINK   https://dfw.autoscale.api.rackspacecloud.com/v1.0/tenant_ID/groups/API_key/policies/Policy_ID/
    ID   cc856885-eb62-454f-836b-efdb56b871d4
    WEBHOOK  (capability URL) https://dfw.autoscale.api.rackspacecloud.com/v1.0/execute/1/Hash/

Policy_Up	Information needed to create the scale-up policy.	

    LINK   https://dfw.autoscale.api.rackspacecloud.com/v1.0/tenant_ID/groups/API_key/policies/Policy_ID/
    ID   961bd7be-80f5-4678-8884-7526b2933f0b
    WEBHOOK  (capability URL) https://dfw.autoscale.api.rackspacecloud.com/v1.0/execute/1/Hash

Next Step: Auto Scale Deployment with Apache Website, Part One: Create Master Cloud Server Image

 
