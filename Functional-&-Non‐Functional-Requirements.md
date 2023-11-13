This page contains all functional and non-functional requirements of this project. The requirements are divided into two groups: 'MVP' and 'Extra':
* MVP requirements describe how the system should work and behave at it's core, they are the most important and must be implemented in full.
* Extra requirements are something that would be nice to have in an end product but something that is not critically needed for the basic use of it.

## MVP
### User Functional Requirements
| # | Description |
| - | --- |
| 1 | The User must be able to easily find Bot in open Telegram search. |
| 2 | The User must be able to see the welcoming information that will introduce Them to the basic functionality of the Bot. |
| 3 | The User must be able to enter Their prompt to the Bot and get fast answer. The prompt being a URL linking a piece of media from one of the following sources: Instagram, TikTok, YouTube Shorts; The answer being the media at that URL address and it's description. |
| 4 | The User must be able to see a meaningful message if the prompt is invalid or if the Bot could not provide the media. |
| 5 | The User must be able to find answers to FAQ by typing the '/help' command. |
| 6 | The User must be able to contact the Support via the Bot. |
| 7 | The User must be able to unsubscribe from all the messages from the Bot. |

### Non-Functional Requirements
#### Performance
| # | Description |
| - | --- |
| 1 | The Bot should respond in less than 1 second to basic messages. |
| 2 | The Bot should respond to media prompts in less than a minute for any images and videos that are shorter than 1 minute. |
| 3 | The Bot should be able to process thousands of users concurrently without steadily increasing response time. |

#### Reliability
| # | Description |
| - | --- |
| 1 | The Bot should respond even in case of failure of loading the media. |
| 2 | The Bot should rely on robust infrastructure providing the least downtime and the fastest recovery. |
| 3 | The Bot downtime should be less than 10%. |

#### Supportability
| # | Description |
| - | --- |
| 1 | The Bot should be available and usable on Telegram. |

#### Supportability
| # | Description |
| - | --- |
| 1 | The Bot code should be self-documenting. |
| 2 | The Bot code should be easy to extend. |
| 1 | The Bot code should be open to integration with other Chatbot APIs, not just Telegram. |

#### Security
| # | Description |
| - | --- |
| 1 | User prompts should not be visible to anyone but Them. |

## Extra
### User Functional Requirements
| # | Description |
| - | --- |
| 1 | The User must be able to order Ads from the Support using Telegram Payment system. |
| 2 | The User must be able to see Ads from the Support. |

### Administrator Functional Requirements
| # | Description |
| - | --- |
| 1 | The Administrator must be able to easily add Ads through the API for the specified period. |
| 2 | The Administrator must be able to easily remove Ads through the API. |
| 3 | The Administrator must be able to configure Ads periodicity through the API. |
