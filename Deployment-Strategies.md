

## MainStream on VM:

Strategy | Description | Benefits | Drawbacks | When to use
-- | -- | -- | -- | --
Big-bang deployment | Simultaneous deployment of all changes, impacting all users at once | Simple and fast implementation | High risk, no easy rollback, downtime for entire application | For small, non-critical applications
Rolling deployment | Gradual rollout of changes to smaller user groups, reducing risk and allowing for easier rollback options | Lower risk, easier rollback, less downtime compared to big bang or recreate | More complex to manage, higher potential for user impact than canary/blue-green | When release frequency is a high priority
Recreate deployment | Recreation of the entire environment with new changes | Simple, predictable | Downtime, limited testing, scalability limitations | When there is a limitation of single version of the app running at one time
Canary deployment | Targeting a subset of users with new changes, allowing for early issue detection and real user feedback | Early issue detection, real user feedback, easy rollback | Slower release process than blue/green, increased infrastructure costs | Real user feedback is a priority
Blue/green deployment | Maintenance of two identical production environments for seamless rollbacks and improved incident response | Easy rollbacks, improved incident response, zero downtime | Additional infrastructure, not suitable for user-dependent rollouts | When release frequency is a priority but there is a low risk tolerance
Shadow deployment | Deploying changes to a parallel environment without impacting users, providing low-risk testing | Low-risk testing with real-world data | Complex setup, monitoring overhead, not suitable for all changes | When testing under load is a priority but downtime tolerance is low

## Kubernetes:

[link](https://overcast.blog/5-kubernetes-deployment-strategies-for-2024-with-examples-8e643953c120)