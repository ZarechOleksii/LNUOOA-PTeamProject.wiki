Here is the pipeline which is launched after changes are commited to the main branch:

![image](https://github.com/ZarechOleksii/LNUOOA-PTeamProject/assets/69851647/c6e6e4bf-690b-4536-92b2-c251172c21be)

Lets go step-by-step:

# Automated
It is visible that it was launched automatically when I merger PR # 6 to the main branch.


# Run-tests
First step of the pipeline is running tests

![image](https://github.com/ZarechOleksii/LNUOOA-PTeamProject/assets/69851647/8064f0c4-f279-408e-aef1-31f3f0f697f2)

In short, we get .NET, launch tests on the test solution. Then we create a short summary of running tests and a separate step with explicit test info:

![image](https://github.com/ZarechOleksii/LNUOOA-PTeamProject/assets/69851647/b432524e-6b7d-4db4-9b3a-24b02a0c4413)
![image](https://github.com/ZarechOleksii/LNUOOA-PTeamProject/assets/69851647/7e621d85-9673-4016-bcdc-1f5131d7cd3d)

If any test fails we do not go to the next steps.


# Build receiver
Build receiver starts after successful testing.

![image](https://github.com/ZarechOleksii/LNUOOA-PTeamProject/assets/69851647/43ac2028-625b-42ad-9dd1-4f5fca3121f7)

This job gets the new semantic version for the application, builds it, publishes it with the mentioned version, displays the version of the application in summary and pushes the published application as an artifact for future deployment.

Versioning strategy used here is semantic, each commit message can be marked with (MAJOR) or (MINOR) or (PATCH) to increase the actual version of the application, it will be tracked via Actions.

![image](https://github.com/ZarechOleksii/LNUOOA-PTeamProject/assets/69851647/aff102dd-4ab1-4e0e-9445-bc52cf5b0b86)


# Build processor
Build processor starts after successful testing.

![image](https://github.com/ZarechOleksii/LNUOOA-PTeamProject/assets/69851647/89ef6567-fadb-4195-9915-39cab76d7434)

Firstly, we login to Azure. Then we build processor docker image using the processor dockerfile. In this dockerfile we make sure the processor is together in container with a browser, which is used to gather media. Then this built image is pushed to Azure Container Registry, from where it will be used for K8S. This completes the job.


# Deploy receiver
Deploy receiver starts only after successful building of processor and receiver.

![image](https://github.com/ZarechOleksii/LNUOOA-PTeamProject/assets/69851647/84489833-c658-468f-bd40-c2552dd6a26a)

Firstly we login to Azure, then we download the artifact which we uploaded in the Build step, then we push this artifact to Azure App Service, this concludes the job.


# Deploy processor 
Deploy processor starts only after successful building of processor and receiver.

![image](https://github.com/ZarechOleksii/LNUOOA-PTeamProject/assets/69851647/5e5e01aa-9ff9-4a14-90e5-dd9f4552bd02)

We login to Azure and to K8S, then we get the K8S context to deploy on it, and then we run the deploy command, which specifies the image from the container registry, which should be used to deploy the application, after new pods are up, changing the old ones, the job is concluded.


