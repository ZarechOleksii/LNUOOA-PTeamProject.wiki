## Overview
SaveVid Telegram Bot uses the Reactor pattern to efficiently and asynchronously process events received from users through the Bot Web-Api. The Reactor pattern allows you to centrally process incoming messages and interact with them by sending them to the appropriate handlers.

## Main features of the Reactor pattern in SaveVid Telegram Bot

### The main component is the Bot Web-Api
The bot uses the Bot Web-Api as a central entry point for all messages from users. When a message is received, the Bot Web-Api interacts with the Reactor pattern, which demultiplies incoming events and routes them to the appropriate handlers.

### Reacting to Events
The Reactor pattern allows you to react asynchronously to various events, such as commands from users (for example, `/start`), or receiving media links.

### Working with the Web-Api Resolver
When the Web API Bot receives a media link from a user, it sends the link and user information to the Web API Resolver. This component, which runs in a Kubernetes cluster with multiple subsystems, can process requests asynchronously using a reactive approach.

### Asynchronous and Scaling
Using the Reactor pattern in SaveVid Telegram Bot allows you to process events asynchronously and efficiently, as well as scale the system using Kubernetes. When the load increases, Kubernetes automatically creates new subsystems (pods), providing flexibility and efficient resource allocation.

## Conclusions
The use of the Reactor pattern in SaveVid Telegram Bot helps to create a flexible and perfectly scalable system that effectively interacts with events in Telegram and provides users with fast and high-quality media content.