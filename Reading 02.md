# Explain the levels of abstraction in AWS to someone without a technical background.
## If you think about what happened in the last 20 years of IT, we have seen a surge of different compute abstractions that changed the way people consume CPU and Memory resources. It all started with **physical (x86) servers** back in the 80s, and then we have seen the industry adding abstraction layers over the years (for example, hypervisors, containers, functions).
## The higher you go in the abstraction levels, the more the cloud provider can add value and can offload the consumer from non-strategic activities. A lot of these activities tend to be “undifferentiated heavy lifting.” We define this as something that AWS customers have to do but that don’t necessarily differentiate them from their competitors (because those activities are table-stakes in that particular industry)
## Instances ( Virtual machine ) abstraction:  Amazon Elastic Compute Cloud (Amazon EC2) is the service that allows AWS customers to launch instances in the cloud. When customers intercept us at this level, they retain responsibility of the guest operating system and above (middleware, applications, etc.) and their lifecycle. AWS has the responsibility for managing the hardware and the hypervisor including their lifecycle. At the very same level of the stack there is also Amazon Lightsail, which “is the easiest way to get started with AWS for developers, small businesses, students, and other users who need a simple virtual private server (VPS) solution. Lightsail provides developers compute, storage, and networking capacity and capabilities to deploy and manage websites and web applications in the cloud.”
## Container
## Function

# What are the control plane and data plane responsible for in container abstraction?
## A containers control plane that is responsible for exposing the API and interfaces to define, deploy, and lifecycle containers. This is also sometimes referred to as the container orchestration layer.
## A containers data plane that is responsible for providing capacity (as in CPU/Memory/Network/Storage) so that those containers can actually run and connect to a network. From a practical perspective this is typically a Linux host or less often a Windows host where the containers get started and wired to the network.

# Where does AWS Lambda fall in the layers of abstraction and what makes it so special? The function abstraction
##  AWS Lambda. Lambda is an execution environment that allows an AWS customer to run a single function. So instead of having to manage and run a full-blown OS instance to run your code, or having to track all software dependencies in a user-built container to run your code, Lambda allows you to upload your code and let AWS figure out how to run it at scale.

# Reference
## <https://aws.amazon.com/blogs/architecture/compute-abstractions-on-aws-a-visual-story/>
## <https://aws.amazon.com/blogs/architecture/compute-abstractions-on-aws-a-visual-story/>
## <https://aws.amazon.com/blogs/architecture/compute-abstractions-on-aws-a-visual-story/>
## <https://aws.amazon.com/blogs/architecture/compute-abstractions-on-aws-a-visual-story/>