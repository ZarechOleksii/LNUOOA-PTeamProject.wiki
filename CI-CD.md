# General
CI/CD in this project is setup via GitHub actions, all runs can be found on respective page.
Currently there is one workflow file for both receiver and processor - [here](https://github.com/ZarechOleksii/LNUOOA-PTeamProject/blob/ddf7da304b0a85c160f0de64e1763fc25141ee0d/.github/workflows/Deploy.yaml).

Current diagram of jobs happening in the workflow:
![image](https://github.com/ZarechOleksii/LNUOOA-PTeamProject/assets/69851647/fc82d860-34e1-4a07-bd07-d17fc014bcaf)


# CI
CI includes running of all the tests included in [Tests solution](https://github.com/ZarechOleksii/LNUOOA-PTeamProject/blob/ddf7da304b0a85c160f0de64e1763fc25141ee0d/Tests/AllTests.sln), which should include all test projects contained in [Tests Folder](https://github.com/ZarechOleksii/LNUOOA-PTeamProject/tree/ddf7da304b0a85c160f0de64e1763fc25141ee0d/Tests).
On the diagram above this happens in "run-tests" job.

Main is a protected branch, to get your changes in main there is a separate workflow, which runs all the checks you need to complete:
![image](https://github.com/ZarechOleksii/LNUOOA-PTeamProject/assets/69851647/9b2b5938-fa98-4bd4-92fd-8c0bf5b04c4a)

Without them you will not be able to merge your changes.
This includes linting, running tests, building and publishing with versioning, gathering code coverage, you can find more info about your stats in the actions tab.

![image](https://github.com/ZarechOleksii/LNUOOA-PTeamProject/assets/69851647/6d55218d-476b-48a6-8af1-2c346f39f9a2)

![image](https://github.com/ZarechOleksii/LNUOOA-PTeamProject/assets/69851647/d734b424-6fbd-441b-bbe1-a174a8bd0232)

![image](https://github.com/ZarechOleksii/LNUOOA-PTeamProject/assets/69851647/8c933718-d900-4495-b640-e5b733d28fc6)

Added semantic versioning, it works by adding (MAJOR) or (MINOR) or (PATCH) to your commit messages and is able to automatically keep track of the version.
Before commit with (MAJOR) message:

![image](https://github.com/ZarechOleksii/LNUOOA-PTeamProject/assets/69851647/d3731e46-c6c9-42e9-a625-e0c16e1e5481)


After commit with (MAJOR) message:

![image](https://github.com/ZarechOleksii/LNUOOA-PTeamProject/assets/69851647/aaf767e8-29a1-431f-ae39-16ef45e7da62)


# CD
After successfully passing CI, we can deploy the parts to Azure.
This happens in the build and deploy jobs on the diagram. Build will not be started unless automated tests pass, and deploy will not start unless build passes. 
Since the project consists of 2 components - receiver and responder, deployment of any of those will not start if building of any of those fails, so that deployed versions are compatible with each other.

For receiver we build and publish WebApp using standard .NET commands, then we upload the artifacts, which are downloaded in deploy job. We then login to Azure and deploy it as an Azure Web App.

For processor we build it as a container image, using a processor [dockerfile](https://github.com/ZarechOleksii/LNUOOA-PTeamProject/blob/ddf7da304b0a85c160f0de64e1763fc25141ee0d/ProcessorDockerfile), login to Azure and push it to a Container Registry on Azure.
To deploy we login to Azure, get Kubernetes context, and deploy this image to the Kubernetes.

Deployment to K8S happens utilizing a [Rolling Update Strategy](https://kubernetes.io/docs/tutorials/kubernetes-basics/update/update-intro/), which is somewhat similar to Blue-Green deployment. This means that the pods in deployment get replaced one by one, meaning that downtime is zero, since Pods are always up and just replace each other.

Deployment process is automated, and happens when changes are merged to the main branch and all the checks are successful.

Deployment environment we have a production Deployment environment, where everything is deployed. 
It consists of: 
* Azure Key Vault, where bot token is stored;

![image](https://github.com/ZarechOleksii/LNUOOA-PTeamProject/assets/69851647/79bb58ef-fbab-4f1a-b498-2bb1f9da42d2)

* Azure Container registry, where built processor images are stored;

![image](https://github.com/ZarechOleksii/LNUOOA-PTeamProject/assets/69851647/a2783758-74b4-4b91-af5a-7a139758e65d)

* Azure K8S service for processor, which is configured to have Load Balancer and Azure access to Azure Key Vault and Container registry;

![image](https://github.com/ZarechOleksii/LNUOOA-PTeamProject/assets/69851647/6b335a2b-a6a1-4f31-887d-ab9377f578a8)

* Azure Web App Service for receiver, which also has the required access to Key Vault.

![image](https://github.com/ZarechOleksii/LNUOOA-PTeamProject/assets/69851647/0822d2a2-4fe5-475b-9d6b-97a448846e58)



