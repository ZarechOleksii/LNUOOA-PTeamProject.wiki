<html xmlns:v="urn:schemas-microsoft-com:vml"
xmlns:o="urn:schemas-microsoft-com:office:office"
xmlns:x="urn:schemas-microsoft-com:office:excel"
xmlns="http://www.w3.org/TR/REC-html40">

<head>

<meta name=ProgId content=Excel.Sheet>
<meta name=Generator content="Microsoft Excel 15">
<link id=Main-File rel=Main-File
href="file:////Users/user1/Library/Group%20Containers/UBF8T346G9.Office/TemporaryItems/msohtmlclip/clip.htm">
<link rel=File-List
href="file:////Users/user1/Library/Group%20Containers/UBF8T346G9.Office/TemporaryItems/msohtmlclip/clip_filelist.xml">
<style>
<!--table
	{mso-displayed-decimal-separator:"\,";
	mso-displayed-thousand-separator:" ";}
@page
	{margin:.75in .7in .75in .7in;
	mso-header-margin:.3in;
	mso-footer-margin:.3in;}
tr
	{mso-height-source:auto;}
col
	{mso-width-source:auto;}
br
	{mso-data-placement:same-cell;}
td
	{padding-top:1px;
	padding-right:1px;
	padding-left:1px;
	mso-ignore:padding;
	color:black;
	font-size:14.0pt;
	font-weight:400;
	font-style:normal;
	text-decoration:none;
	font-family:"Aptos Narrow", sans-serif;
	mso-font-charset:0;
	mso-number-format:General;
	text-align:general;
	vertical-align:bottom;
	border:none;
	mso-background-source:auto;
	mso-pattern:auto;
	mso-protection:locked visible;
	white-space:nowrap;
	mso-rotate:0;}
.xl65
	{font-family:"Aptos Display";
	mso-generic-font-family:auto;
	mso-font-charset:1;
	border:.5pt solid windowtext;
	background:#F2CEEF;
	mso-pattern:black none;}
.xl66
	{font-family:"Aptos Display";
	mso-generic-font-family:auto;
	mso-font-charset:1;
	border:.5pt solid windowtext;}
.xl67
	{color:#1F1F1F;
	font-family:"Aptos Display";
	mso-generic-font-family:auto;
	mso-font-charset:1;
	border:.5pt solid windowtext;
	background:#F2CEEF;
	mso-pattern:black none;}
.xl68
	{color:#1F1F1F;
	font-family:"Aptos Display";
	mso-generic-font-family:auto;
	mso-font-charset:1;
	border:.5pt solid windowtext;}
.xl69
	{font-family:"Aptos Display";
	mso-generic-font-family:auto;
	mso-font-charset:1;
	border:.5pt solid windowtext;
	background:#DAF2D0;
	mso-pattern:black none;}
.xl70
	{color:#1F1F1F;
	font-family:"Aptos Display";
	mso-generic-font-family:auto;
	mso-font-charset:1;
	border:.5pt solid windowtext;
	background:#DAF2D0;
	mso-pattern:black none;}
.xl71
	{font-family:"Aptos Display";
	mso-generic-font-family:auto;
	mso-font-charset:1;
	border:.5pt solid windowtext;
	background:#C0E6F5;
	mso-pattern:black none;}
.xl72
	{color:#1F1F1F;
	font-family:"Aptos Display";
	mso-generic-font-family:auto;
	mso-font-charset:1;
	border:.5pt solid windowtext;
	background:#C0E6F5;
	mso-pattern:black none;}
.xl73
	{font-family:"Aptos Display";
	mso-generic-font-family:auto;
	mso-font-charset:1;
	border:.5pt solid windowtext;
	background:#FBE2D5;
	mso-pattern:black none;}
.xl74
	{color:#1F1F1F;
	font-family:"Aptos Display";
	mso-generic-font-family:auto;
	mso-font-charset:1;
	border:.5pt solid windowtext;
	background:#FBE2D5;
	mso-pattern:black none;}
.xl75
	{font-family:"Aptos Display";
	mso-generic-font-family:auto;
	mso-font-charset:1;
	border-top:none;
	border-right:.5pt solid windowtext;
	border-bottom:.5pt solid windowtext;
	border-left:.5pt solid windowtext;}
.xl76
	{font-weight:700;
	font-family:"Aptos Display";
	mso-generic-font-family:auto;
	mso-font-charset:1;
	border:1.0pt solid windowtext;}
-->
</style>
</head>

<body link="#467886" vlink="#96607D">


Test | Test   Category | Test   Description | Pass/Fail | Notes
-- | -- | -- | -- | --
1 | General   Functionality | User   sends a message to the bot | Pass | Message is received by the bot
2 | General   Functionality | User   sends a "/start" command | Pass | Bot greets the user and provides introductory message
3 | General   Functionality | User   sends a "/help" command | Pass | Bot displays a help message with available commands
4 | General   Functionality | User   sends a "/websites" command | Pass | Bot displays a list of relevant websites
5 | General   Functionality | User   sends a media file (e.g., image) | Pass | Progress bar indicates upload progress
6 | General   Functionality | User   uploads a media file | Pass | Upload is successful and the file is stored
7 | General   Functionality | User   cancels a media upload in progress | Pass | Upload is cancelled and no file is stored
8 | General   Functionality | User   tries to download media from a website not supported by the bot | Pass | Bot informs the user that the website is not   supported
9 | General   Functionality | User   provides feedback on the bot's functionality or user experience through an   integrated channel (e.g., "/feedback" command) | Pass/Fail | Bot acknowledges the feedback and provides a way for   the user to submit detailed comments or suggestions
10 | General   Functionality | User   tries to download an Instagram account that is private | Pass | Bot informs the user that downloading from private   accounts is not possible
11 | General   Functionality | User   tries to download content larger than the supported file size limit | Pass | Bot informs the user about the file size limitation   and upload fails
12 | General   Functionality | User   tries to download an unsupported media format (e.g., unsupported video codec) | Pass | Upload fails and the bot informs the user about the   incompatibility
13 | General   Functionality | There   are multiple downloadable files in an Instagram carousel | Pass | Bot allows user to download all files individually
14 | General   Functionality | There   are multiple downloadable videos in a TikTok carousel | Pass | Bot allows user to download all videos individually
15 | General   Functionality | User   sends a command ("/start") in a group chat | Pass | Bot responds to the command in the group chat, and   all members can see the response
16 | General   Functionality | User   (who is a channel administrator) sends a command ("/start") in a   channel | Pass | Bot responds to the command in the channel, and all   subscribers can see the media result
17 | General   Functionality | User   sends an inline query with the bot's username anywhere in Telegram (private   chat, group chat, channel) | Pass | Bot responds to the inline query with relevant   information or media results
18 | General   Functionality | User   sends an invalid command (e.g., "/xyz") | Pass | Bot responds with an error message indicating the   command is invalid and provides information on how to use the bot correctly
19 | General   Functionality | User   submits a feedback message through an appropriate channel (e.g.,   "/feedback" command) | Pass | The feedback message is received by the developers   through a designated channel (e.g., email, messaging platform)
20 | General   Functionality | User   sends a command during bot maintenance | Pass | Bot returns a message indicating it is under   maintenance and cannot process requests currently
21 | General   Functionality | User   sends a command during high bot usage | Pass | Bot responds to the command within a reasonable   timeframe (e.g., few seconds)
22 | General   Functionality | User   interacts with the bot using natural language queries (if supported) | Pass/Fail | Bot understands the intent behind the user's query   and provides relevant responses or completes the requested actions
23 | General   Functionality | User   sends a command requesting a video | Pass | Bot response includes the video and the source link   below it.
24 | General   Functionality | User   sends a large number of requests within a short period | Pass/Fail | Bot responds with a message indicating it's   overloaded and cannot process the request at this time.
25 | General   Functionality | System   generates a report for the BA showing the number of active users who   interacted with the bot in a certain period (e.g., last week) | Pass/Fail | The report is generated successfully and displays the   number of active users
26 | General   Functionality | System   generates a report for the BA showing the number of users who were previously   active but haven't interacted with the bot for a defined duration (e.g., last   month) | Pass/Fail | The report is generated successfully and displays the   number of inactive users
27 | General   Functionality | User   interacts with the bot for an extended period. | Pass/Fail | Bot session remains stable and doesn't experience   memory leaks or crashes.
28 | General   Functionality | User's   internet connection drops while interacting with the bot. | Pass/Fail | Bot gracefully handles the disconnection and allows   the user to resume the interaction after reconnection.
29 | General   Functionality | User   spams the bot with messages in a short period. | Pass/Fail | Bot implements rate limiting to prevent overloading   and responds with an appropriate message.
30 | General   Functionality | User   loses internet connection while the bot is processing a request. | Pass/Fail | Bot handles the timeout gracefully and informs the   user upon reconnection (if applicable).
31 | General   Functionality | User   experiences an internal error message from the bot. | Pass/Fail | Bot gracefully handles the error, logs the issue, and   recovers functionality as soon as possible.
32 | General   Functionality | User   encounters a situation not covered by the existing test cases. | Pass/Fail | The bot handles the unexpected situation gracefully   and logs the issue for further investigation
33 | General   Functionality | User   interacts with the bot using voice commands (if supported) | Pass/Fail | Bot accurately recognizes voice commands and performs   the requested actions
34 | General   Functionality | User   receives a notification from the bot about an update or new feature (if   applicable). | Pass/Fail | User receives a clear notification within the bot   interface informing them about the update or new feature
35 | General   Functionality | Multiple   users interact with the bot simultaneously. | Pass/Fail | Bot handles concurrent user requests efficiently and   maintains responsiveness for all users
36 | General   Functionality | User   interacts with the bot through a web interface (if applicable) | Pass/Fail | The web interface functions correctly and provides a   user-friendly experience for interacting with the bot
37 | General   Functionality | User   searches for content within the bot using keywords or filters (if applicable) | Pass/Fail | Bot returns relevant search results based on the   user's query and allows for filtering options (if applicable)
38 | General   Functionality | User   interacts with the bot through a mobile application (if applicable) | Pass/Fail | The mobile application functions correctly and   provides a user-friendly experience for interacting with the bot
39 | General   Functionality | The   bot is taken offline for scheduled maintenance. | Pass/Fail | Users are notified in advance about the maintenance   window and the bot resumes normal operation after the scheduled time
40 | General   Functionality | The   bot encounters an unexpected system error. | Pass/Fail | Bot recovers from the error gracefully, logs the   issue, and minimizes impact on user experience
41 | General   Functionality | The   bot experiences a sudden surge in traffic. | Pass/Fail | Bot gracefully handles the increased load and avoids   service disruptions
42 | General   Functionality | User   interacts with the bot for an extended period while being idle (e.g., no   commands sent). | Pass/Fail | Bot remains responsive and doesn't disconnect the   user session unexpectedly
43 | Content   Download & Playback | User   performs an action that requires specific permissions (e.g., downloading   private content). | Pass/Fail | Bot verifies user permissions and restricts access if   necessary.
44 | Content   Download & Playback | User   requests a media file with a corrupted download link. | Pass/Fail | Bot detects the corrupted link and informs the user   about the issue.
45 | Content   Download & Playback | User   requests a media file that is no longer available on the original source. | Pass/Fail | Bot informs the user that the content cannot be found   and suggests alternatives (if possible).
46 | Content   Download & Playback | User   requests a download for a content type not explicitly supported by the bot   (e.g., documents). | Pass/Fail | Bot informs the user that the content type is not   downloadable.
47 | Content   Download & Playback | User   requests a download for a media file with a very long filename. | Pass/Fail | Bot handles long filenames appropriately and doesn't   experience errors during download or storage.
48 | Content   Download & Playback | User   requests to download multiple files simultaneously. | Pass/Fail | Bot allows concurrent downloads and manages them   efficiently.
49 | Content   Download & Playback | User   pauses and resumes a download in progress. | Pass/Fail | Download resumes successfully from the point of   interruption.
50 | Content   Download & Playback | User   cancels a download in progress. | Pass/Fail | Download is aborted gracefully and partially   downloaded file is cleaned up (if applicable).
51 | Content   Download & Playback | User   encounters an unexpected error message from the bot. | Pass/Fail | Error message is clear, informative, and provides   potential solutions or suggests contacting support.
52 | Content   Download & Playback | User   downloads a media file with age restrictions (if applicable) | Pass/Fail | Bot prompts the user for age verification (if   applicable) and restricts access if user doesn't meet the requirements
53 | Content   Download & Playback | User   downloads a media file exceeding the total storage limit (if applicable) | Pass/Fail | Bot informs the user about the storage limit and   restricts further downloads until space is freed up
54 | Content   Download & Playback | User   downloads a media file containing chapters or playlists (if applicable) | Pass/Fail | Downloaded file preserves the chapter/playlist   structure and allows the user to navigate within the content
55 | Content   Download & Playback | User   downloads a media file that requires conversion to a compatible format for   playback | Pass/Fail | Bot automatically converts the file to a compatible   format during download (if applicable) or informs the user about the need for   external conversion tools
56 | Content   Download & Playback | User   downloads a media file and verifies its integrity (e.g., checksum) | Pass/Fail | Downloaded file matches the original source and is   free from corruption
57 | Content   Download & Playback | User   attempts to download a media file exceeding the daily download limit (if   applicable) | Pass/Fail | Bot informs the user about the download limit and   restricts further downloads until the limit resets
58 | Content   Download & Playback | User   downloads a media file with subtitles (if available) | Pass/Fail | Downloaded file includes subtitles and the user can   select the desired language (if applicable)
59 | Content   Download & Playback | User   downloads a media file with subtitles (if available) | Pass/Fail | Downloaded file includes subtitles and the user can   select the desired language (if applicable)
60 | Content   Download & Playback | User   downloads a media file and verifies its playback functionality (e.g., video   plays without errors) | Pass/Fail | Downloaded file plays correctly on a compatible media   player
61 | Content   Download & Playback | User   downloads a media file with metadata (e.g., title, artist) and verifies its   accuracy | Pass/Fail | Downloaded file metadata matches the information on   the original source
62 | Content   Download & Playback | User   downloads a media file that is geologically restricted (if applicable) | Pass/Fail | Bot informs the user about the geographical   restrictions and prevents download if the user is located in a restricted   region
63 | Content   Download & Playback | User   downloads a media file containing adult content (if applicable) | Pass/Fail | Bot implements age verification or restricts access   to adult content based on user settings (if applicable)
64 | Content   Download & Playback | User   downloads a media file that is damaged or incomplete on the source website | Pass/Fail | Bot detects the issue and informs the user, offering   to try downloading again or suggesting alternative sources (if possible)
65 | Content   Download & Playback | User   downloads a media file with different quality options (if available) | Pass/Fail | User can select the desired quality option (e.g., HD,   SD) and the downloaded file matches the chosen quality
66 | Content   Download & Playback | User   attempts to download copyrighted content without explicit permission | Pass/Fail | Bot informs the user about copyright restrictions and   discourages download
67 | Security   & Privacy | User   attempts to inject malicious code or commands into the bot interface. | Pass/Fail | Bot sanitizes user input and prevents code execution   vulnerabilities.
68 | Security   & Privacy | User   investigates the bot's code or data storage for sensitive information   exposure. | Pass/Fail | No sensitive user data is exposed in plain text or   through insecure storage methods.
69 | Security   & Privacy | User   inquires about the bot's data privacy practices. | Pass/Fail | Bot readily provides a link to the privacy policy or   offers clear explanations on data collection and usage.
70 | Security   & Privacy | User   sends a message in a language not supported by the bot (if applicable). | Pass/Fail | Bot gracefully handles the unsupported language and   offers options (e.g., translation, limited functionality message).
71 | Security   & Privacy | User   attempts to access the bot through an unauthorized method (e.g., directly   through API). | Pass/Fail | Bot rejects unauthorized access and logs the attempt.
72 | Security   & Privacy | User   attempts to upload a malicious file (e.g., virus) | Pass/Fail | Bot detects the malicious file and prevents upload
73 | Security   & Privacy | User   attempts to share private information (e.g., credit card number) through the   bot | Pass/Fail | Bot discourages sharing private information and   suggests alternative secure channels for such communication
74 | Security   & Privacy | User   clicks on a suspicious link shared by the bot (if applicable) | Pass/Fail | Bot warns the user about the potential risks of   clicking on unknown links
75 | Security   & Privacy | User   reports a security vulnerability or suspicious activity within the bot. | Pass/Fail | Bot developers acknowledge the report, investigate   the issue, and take necessary actions to address the vulnerability
76 | User   Management & Analytics | User   attempts to send a monetary tip to the developers (if tipping functionality   is enabled) | Pass/Fail | The payment system allows the user to send a tip   successfully
77 | User   Management & Analytics | User   requests deletion of their account | Pass/Fail | Bot allows user to delete their account and all   associated data
78 | User   Management & Analytics | User   requests deletion of their download history or account information. | Pass/Fail | Bot allows users to delete their download history and   account information upon request.
79 | User   Management & Analytics | User   initiates the advertisement ordering process (if available) | Pass/Fail | Bot guides the user through the advertisement   ordering process
80 | User   Management & Analytics | User   tries to register a new account with an invalid email address | Pass/Fail | Bot rejects the registration and prompts the user to   enter a valid email address
81 | User   Management & Analytics | User   tries to register a new account with a username that already exists | Pass/Fail | Bot rejects the registration and informs the user   that the username is taken
82 | User   Management & Analytics | User   forgets their password and requests a reset | Pass/Fail | Bot sends a password reset link to the user's   registered email address
83 | User   Management & Analytics | User   receives a password reset link and uses it to set a new password | Pass/Fail | User can successfully log in with the new password
84 | User   Management & Analytics | User   attempts to log in with an incorrect password | Pass/Fail | Bot informs the user that the password is incorrect   and allows a limited number of retries before locking the account
85 | User   Management & Analytics | User   logs in from a new device and receives a notification (if 2FA is enabled) | Pass/Fail | User receives a notification informing them about a   login from a new device and allows them to take action if necessary (e.g.,   approve or deny the login)
86 | User   Management & Analytics | User   enables two-factor authentication (2FA) for their account (if available) | Pass/Fail | User can successfully enable 2FA for their account
87 | User   Management & Analytics | User   disables two-factor authentication (2FA) for their account (if available) | Pass/Fail | User can successfully disable 2FA for their account   (may require additional verification)
88 | User   Management & Analytics | User   with admin privileges attempts to create a new user account with a specific   role (e.g., editor, moderator) | Pass/Fail | User with admin privileges can create new user   accounts and assign appropriate roles
89 | User   Management & Analytics | User   attempts to access a feature requiring a higher permission level | Pass/Fail | Bot denies access and informs the user that they do   not have the necessary permissions
90 | User   Management & Analytics | User   encounters an error message while managing account settings | Pass/Fail | Error message is clear, informative, and provides   guidance on how to resolve the issue
91 | User   Management & Analytics | System   generates reports for user activity (e.g., new registrations, content   downloads) | Pass/Fail | The report is generated successfully and displays   relevant user activity data
92 | User   Management & Analytics | User   submits a suggestion for improvement | Pass/Fail | The suggestion is received by the developers and   reviewed for potential implementation
93 | User   Management & Analytics | User   interacts with the bot tutorial or help section | Pass/Fail | The tutorial or help section provides clear and   concise instructions on how to use the bot's features
94 | User   Management & Analytics | User's   account is inactive for a prolonged period (if applicable) | Pass/Fail | Bot automatically suspends the account or prompts the   user to confirm continued use after a defined period of inactivity
95 | User   Management & Analytics | User   integrates their account with third-party services (if applicable) | Pass/Fail | User can successfully connect their bot account with   other relevant services
96 | User   Management & Analytics | User   receives an email notification about their account activity (e.g., successful   login, password change) | Pass/Fail | User receives timely notifications about important   account activities and can identify suspicious activity if needed
97 | User   Management & Analytics | User   requests technical support through an integrated channel (e.g.,   "/support" command) | Pass/Fail | Bot provides contact information or redirects the   user to appropriate support channels
98 | User   Management & Analytics | User   attempts to create multiple accounts with the same email address | Pass/Fail | Bot prevents the creation of duplicate accounts with   the same email address
99 | User   Management & Analytics | User   attempts to create an account with a username that violates the bot's terms   of service (e.g., offensive language) | Pass/Fail | Bot rejects the registration and informs the user   about the violation in the terms of service
100 | User   Management & Analytics | User   customizes their notification settings within the bot (if applicable) | Pass/Fail | User can successfully choose which notifications they   want to receive from the bot



</body>

</html>
