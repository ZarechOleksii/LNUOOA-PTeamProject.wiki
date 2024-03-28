Roles/Actors descriptions: <br>
User - a Telegram user who wants to download a video or photo file from Instagram via Telegram<br>
PO - product owner, the person who is making profit and is the stakeholder<br>
BA - business analyst, a person responsible for finances<br>

# Functional requirements
Use Story Number | As a <type of user> | I want to <goal> | So that <result>
-- | -- | -- | --
1 | User | use a bot in Telegram | It is easily accessible
2 | User | know the progress of media being sent | I know that it is in progress and not bugged
3 | User | have a Help command | I can know how to use the bot
4 | User | have a Start command | I know how to use the bot when first message him
5 | User | have a Websites command | I can know for which websites bot is usable
6 | User | be told when something goes wrong | I do not wait for the media which will not arrive
7 | User | be told when the website I provide is not supported | I know which websites work
8 | User | use bot for Instagram photos | I can have downloadable photo file
9 | User | use bot for Instagram reels | I can have downloadable video file
10 | User | use bot for Instagram carousels | I can have all files from the carousel as downloadable files
11 | User | use bot for Youtube Shorts | I can have downloadable video file
12 | User | use bot for TikTok Videos | I can have downloadable video file
13 | User | use bot for TikTok Carousels | I can have multiple downloadable photos
14 | User | be told when Instagram account is private | I know that bot cannot download these files
15 | User | see to be able to use the bot for large Instagram videos | I have access to any content I like
16 | User | be able to use a bot directly while chatting with him | I can have results to download
17 | User | be able to use the bot via a command while he is present in a group chat | All members of the group chat can see the result
18 | User | be able to use the bot via a command while he is a channel administrator | All channel subscribers can see the media result
19 | User | be able to use the bot via inline messages anywhere on Telegram | I can have the result from the bot without adding him anywhere
20 | User | be told about the proper usage of the bot if my input is wrong | I can fix my input and get a proper result
21 | User | be able to contact the developers | Issues I face might be fixed, or feature can be requested
22 | User | be able to thank the developers monetarily | they keep doing good work
23 | User | to when bot is under maintenance | I do not wait for it to give results when they won't be there
24 | User | the bot to be independent of its workload | it is responsive even during busy hours
25 | User | be able to order an advertisement | so I can advertise what I want
26 | User | have source link in the response message together with the video | so that people could see the original version
27 | User | make sure that one user cannot send too many requests | the system is stable when being sent spam
28 | BA | know the active amount of users | I know the audience the bot can reach
29 | BA | know the total amount of users | I know how many people have stopped using the bot
30 | PO | see that bot sends advertisements with the results | we can make a profit from it
31 | PO | see the number of times each advertisement was shown | to provide to potential customers
32 | PO | see that advertisements are shown a specified amount of times | so that customers get as many views as they order
33 | PO | see that bot includes its tag in messages | so that potential new users have easier access


# Non-functional requirements
Use Story Number | As a <type of user> | I want to <goal> | So that <result>
-- | -- | -- | --
34 | BA | the deployment to cost less than 50$ per month | we are within the budget
35 | User | I want ordinary photos to be sent within 5 seconds | I can access media content quickly and efficiently
36 | User | I want videos to be sent within 10 seconds for each minute of the video | I can access media content quickly and efficiently
37 | User | have access of bot for 99% over any given month | I can use the bot at any time reliably
38 | User | the functionality to be easy to understand | I can navigate its features effortlessly
39 | User | make sure automatically restarts when it goes down | I can use the bot at any time reliably
40 | User | make sure the bot scales horizontally | it handles increased traffic without losing performance
41 | User | to be notified about changes to the bot | I can use new functionality better
42 | User | be sure that my data is stored safely | so that my information is protected
43 | User | have two-way communication with the developer team | I could know when my issues are resolved
44 | User | have access to bot in multiple languages | I could use it in my own language comfortably
45 | User | make sure the bot to undergo security audits | I know that my data is safe
46 | User | make sure that bot spends less time sending media which is not requested for the first time | I can access media content quickly and efficiently
47 | PO | make sure that potential advertisement buyers can see the possibility to order ads | so that we attract more customers
48 | PO | codebase to be well-structured and documented | the bot remains reliable and adaptable over time
49 | PO | receive real time alerts about environment failures | so that it could be fixed more easily
50 | PO | have access to failed messages or any other errors | so developers can fix it quickly 


