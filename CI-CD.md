# General
CI/CD in this project is setup via GitHub actions, all runs can be found on respective page.
Currently there is one workflow file for both receiver and processor - [here](https://github.com/ZarechOleksii/LNUOOA-PTeamProject/blob/ddf7da304b0a85c160f0de64e1763fc25141ee0d/.github/workflows/Deploy.yaml).

Current diagram of jobs happening in the workflow:
![image](https://github.com/ZarechOleksii/LNUOOA-PTeamProject/assets/69851647/fc82d860-34e1-4a07-bd07-d17fc014bcaf)


# CI
CI includes running of all the tests included in [Tests solution](https://github.com/ZarechOleksii/LNUOOA-PTeamProject/blob/ddf7da304b0a85c160f0de64e1763fc25141ee0d/Tests/AllTests.sln), which should include all test projects contained in [Tests Folder](https://github.com/ZarechOleksii/LNUOOA-PTeamProject/tree/ddf7da304b0a85c160f0de64e1763fc25141ee0d/Tests).
On the diagram above this happens in "run-tests" job.

![image](https://github.com/ZarechOleksii/LNUOOA-PTeamProject/assets/69851647/b662d4ff-be85-4765-8f78-ebea62dbe289)
![image](https://github.com/ZarechOleksii/LNUOOA-PTeamProject/assets/69851647/a3ce796e-7dca-4ef6-8b15-4ed6f5a83517)

Here we see that tests from all three projects in the solution are run the step and pass successfully.

# CD
After successfully passing CI, we can deploy the parts to Azure.
This happens in the build and deploy jobs on the diagram. Build will not be started unless automated tests pass, and deploy will not start unless build passes. 
Since the project consists of 2 components - receiver and responder, deployment of any of those will not start if building of any of those fails, so that deployed versions are compatible with each other.

For receiver we build and publish WebApp using standard .NET commands, then we upload the artifacts, which are downloaded in deploy job. We then login to Azure and deploy it as an Azure Web App.

For processor we build it as a container image, using a processor [dockerfile](https://github.com/ZarechOleksii/LNUOOA-PTeamProject/blob/ddf7da304b0a85c160f0de64e1763fc25141ee0d/ProcessorDockerfile), login to Azure and push it to a Container Registry on Azure.
To deploy we login to Azure, get Kubernetes context, and deploy this image to the Kubernetes.

Deployment to K8S happens utilizing a [Rolling Update Strategy](https://kubernetes.io/docs/tutorials/kubernetes-basics/update/update-intro/), which is somewhat similar to Blue-Green deployment. This means that the pods in deployment get replaced one by one, meaning that downtime is zero, since Pods are always up and just replace each other.

