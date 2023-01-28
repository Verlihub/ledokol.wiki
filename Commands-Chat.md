# Operator Chat Commands<br>
## Chat History
` !ophistory <lines> ` <br> Operator chat history<br><br>
` !histdel <text> ` <br> Delete history messages by text<br><br>
` !histclean ` <br> Delete all history messages<br><br>
## Chat Mode<br>
` !mode <lre> <mode> ` <br> Force chat mode for user

Variable | Value
----- | -----
lre |
mode |
use
 
` !mode ` <br> Chat mode user list <br><br>
` !say <nick> <message> ` <br> Speak from other nick <br><br>
` !clear ` <br> Clear main chat <br><br>
## Chat Replacer<br>
` !repladd <"lre"> <"replace"> <maxclass> [flags] ` <br> Add chat replacer

Variable | Value
----- | -----
lre |
replace |
maxclass |
flags |
<br>
` !repllist ` <br> Chat replacer <br><br>
` !repldel <identifier> ` <br> Delete chat replacer
* identifier = 

` !replexadd <nick or ip> ` <br> Add chat replacer exception <br><br>
` !replexlist ` <br> Chat replacer exception list <br><br>
` !replexdel <nick or ip> ` <br> Delete chat replacer exception <br><br>
## Chat Responder<br>
` !respadd <"lre"> <"reply"> <maxclass> ` <br> Add chat responder
* lre =
* replace =
* maxclass = 

` !resplist ` <br> Main chat responder list <br><br>
` !respdel <identifier> ` <br> Delete chat responder <br><br>
` !respexadd <nick or ip> ` <br> Add chat responder exception <br><br>
` !respexlist ` <br> Chat responder exception list <br><br>
` !respexdel <nick or ip> ` <br> Delete chat responder exception  <br><br>
## News Items<br>
` !newsadd <string> ` <br> Add news item <br><br>
` !newsdel <date> ` <br> Delete news items <br><br>
## Offline Messages
` !offlist ` <br> List stored offline messages<br><br>
` !offdel <date> ` <br> Delete offline messages by date<br><br>
` !offclean ` <br> Delete all offline messages<br><br>
## Reminders<br>
Reminders will only work if you enable reminder process by setting `remrunning` to `1`. 
` !remadd <identifier> <content> <minclass> <maxclass> <destination> <interval> ` <br> Add reminder ` <br><br>
`  !remlist ` <br> Reminder list ` <br><br>
`  !remshow <identifier> ` <br> Reminder preview ` <br><br>
`  !remdel <identifier> ` <br> Delete reminder <br><br>

* `<destination>` : 0 - Main Chat, 1 - Private Chat, 2 - Both Main Chat and Private Chat
* `<interval>` : Interval time in minutes.

## Triggers<br>
` !trigadd <identifier> <"content"> <minclass> <maxclass> ` <br> Add trigger <br><br>
` !triglist ` <br> Trigger list <br><br>
` !trigdel <identifier> ` <br> Delete trigger <br><br>
## Welcome Messages<br>
` !wmforce <type> <nick> [message] ` <br> Force welcome message for user <br><br>
` !wmlist ` <br> Welcome message list <br><br>
` !wmdel <nick> ` <br> Delete user and his welcome messages <br><br>
## Releases
` !reladd <"name"> <"category"> [tth] ` <br> Add new release<br><br>
` !reldel <type> <name> ` <br> Delete releases<br><br>
` !rellist <type> <lines> [category or publisher] ` <br> List of available releases<br><br>
` !relfind <name> ` <br> Find release by name or category<br><br>
# User Chat Commands<br>
` +mode <mode> ` <br> Set your chat mode<br><br>
` +offmsg <nick> <message> ` <br> Offline message to user<br><br>
` +calculate <equation> ` <br> Calculate an equation<br><br>
` +hubnews <lines> ` <br> Read hub news<br><br>
` +showtopic ` <br> Current topic<br><br>
` +showhubs ` <br> Show friendly hubs<br><br>
` +history <lines> ` <br> Main chat history<br><br>
` +myhistory <lines> ` <br> Your main chat history<br><br>
