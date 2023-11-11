A diagram below allows us to take a loot at the general architecture of the project.
![image](https://github.com/ZarechOleksii/LNUOOA-PTeamProject/assets/69851647/2d651e37-1de1-4c0f-b886-01a3265e69fb)

When user sends a message to the Telegram Bot, the message will be received via Bot Web-Api, which will handle it in multiple ways.

If it is a command (e.g. /start) then it can just return the instructions about how the bot should be used. 

If it is a link from which we should get media then it sends this link and the user who asked for this media to the Resolver Web-Api.

Resolver Web-Api is located in a Kubernetes cluster and there will be multiple pods for this. The reason for that is because it might take some time to get the media we need, and in case of increasing loads Kubernetes can auto-scale, providing more and more pods to handle those requests. After getting the media the resolver is going to send saved media to the user which was provided by the Resolver Web-Api.

This way there is a single entry point for Telegram requests, yet multiple handlers, which can auto-scale to handle increased loads.