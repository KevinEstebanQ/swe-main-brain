[[IBM backend]]

OpenShift is an enterprise ready Kubernetes container platform built for an open hybrid cloud strategy

## BuildConfig
![[Pasted image 20260317131438.png]]

define a build input

![[Pasted image 20260317133357.png]]
## triggers
OpenShift offers several types of build triggers, each designed to respond to different events or changes in your environment. The main types of build triggers are:

1. **Webhook Triggers**
    
2. **Image Change Triggers**
    
3. **Configuration Change Triggers**

### Webhook Triggers

**Webhook triggers** are a powerful feature that allows builds to be initiated via HTTP requests. These triggers are commonly used to integrate with external systems, such as GitHub, to automate builds based on specific repository events. When a webhook trigger is configured, it sets up an endpoint in OpenShift that listens for HTTP POST requests. For instance, GitHub can be configured to send a request to this endpoint whenever a new commit is pushed to a repository, a pull request is merged, or other specified events occur. This request triggers the build process in OpenShift, ensuring that the latest code changes are automatically built and deployed.

### Image Change Triggers

**Image change triggers** automatically initiate builds when a new version of a container image becomes available. This type of trigger is particularly useful for maintaining up-to-date applications with the latest dependencies or security patches.

#### How Image Change Triggers Work

When an image change trigger is set up, it monitors a specified container image for updates. For example, if your application relies on a Node.js base image, an image change trigger can be configured to detect updates to this base image. When a new version of the image is available, the trigger initiates a build process to incorporate the updated image into your application.

### Configuration Change Triggers

**Configuration change triggers** initiate builds when a new BuildConfig resource is created or an existing one is modified. These triggers allows builds to automatically reflect changes in the build configuration, such as updates to source code repositories or changes in build strategies.

#### How Configuration Change Triggers Work

Configuration change triggers monitor the BuildConfig resources in OpenShift. Whenever a new BuildConfig is created or an existing one is updated, the trigger automatically starts a new build. The triggers ensure that any changes in the build configuration are immediately applied to the application, keeping it in sync with the latest configuration settings.



 Recall that `oc` comes with a copy of `kubectl`, so all the `kubectl` commands can be run with `oc`
## OpenShift CLI
| Command        | Description                      |
| -------------- | -------------------------------- |
| **oc get**     | Displays a resource.             |
| **oc project** | Switches to a different project. |
| **oc version** | Displays version information     |



