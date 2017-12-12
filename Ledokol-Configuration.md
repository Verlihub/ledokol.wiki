# Ledokol Configuration
## Default Ledokol Configuration
Below are the default configuration values for Ledokol, the configuration descriptions and the accepted configuration values. 
### Configuration Notes
* Where a text or string value is required "quoted text" should be used when submitting the command through the hubs command line unless otherwise noted.
* Set any class variable to 11 to disable the function.
* Make sure that everything equivalent and above scanbelowclass are trusted classes.
* 0 means disabled and 1 means enabled in 0 or 1 variables.
* All changes takes effect immediately, no restart is required.
* Read here about asterisk support.
* Some variables can be set to empty values, which allows for example the possibility of permanent ban.

_ _ _

##### ` mincommandclass`
 **Default Value: `4`**

Command Description | Input Type | Accepted Parameters
--- | --- | ---
Minimum operator class that can use Ledokol operator commands | int | 3, 4, 5 or 10<br>
<br>
##### ` minusrcommandclass`
 **Default Value: `0`**

Command Description | Input Type | Accepted Parameters
--- | --- | ---
Minimum user class that can use Ledokol user commands | int | 0, 1, 2, 3, 4, 5 or 10<br>
<br>
##### ` commandstopm`
 **Default Value: `1`**

Command Description | Input Type | Accepted Parameters
--- | --- | ---
Ledokol command output destination is PM | bool | 0 or 1<br>
<br>
##### ` scanbelowclass`
 **Default Value: `3`**

Command Description | Input Type | Accepted Parameters
--- | --- | ---
Class below this will be scanned for different actions that are enabled | int | 1, 2, 3, 4, 5 or 10<br>
<br>
##### ` thirdacttime`
 **Default Value: `1d`**

Command Description | Input Type | Accepted Parameters
--- | --- | ---
Temporary ban time for 3rd action | string | #s, #m, #h, #d, #w #M or #y where # represents a number<br>
<br>
##### ` seventhacttime`
 **Default Value: ` `**

Command Description | Input Type | Accepted Parameters
--- | --- | ---
Temporary ban time for 7th action | string | #s, #m, #h, #d, #w #M or #y where # represents a number<br>
<br>
##### ` sixthactaddr`
 **Default Value: `"nemesis.te-home.net"`**

Command Description | Input Type | Accepted Parameters
--- | --- | ---
Redirect address for 6th action | string | Hub address<br>
<br>
##### ` ninthactrepmsg`
 **Default Value: `Sorry. I won't be spamming this hub again.`**

Command Description | Input Type | Accepted Parameters
--- | --- | ---
Redirect address for 6th action | string | Hub address<br>
<br>
##### ` enableantispam`
 **Default Value: `1`**

Command Description | Input Type | Accepted Parameters
--- | --- | ---
Antispam is enabled | bool | 0 or 1<br>
<br>
##### ` antispamdebug`
 **Default Value: `0`**

Command Description | Input Type | Accepted Parameters
--- | --- | ---
Antispam DeBug is enabled | bool | 0 or 1<br>
<br>
##### ` antibelowclass`
 **Default Value: `2`**

Command Description | Input Type | Accepted Parameters
--- | --- | ---
Minimum Class that AntiSpam scan below | int | 1, 2, 3, 4, 5 or 10<br><br>
<br>
##### ` allowspamtoops`
 **Default Value: `0`**

Command Description | Input Type | Accepted Parameters
--- | --- | ---
AntiSpam is allowed to Operators is enabled | bool | 0 or 1<br>
<br>
##### ` checkcmdspam`
 **Default Value: `1`**

Command Description | Input Type | Accepted Parameters
--- | --- | ---
 | bool | 0 or 1<br>
<br>
##### ` antikreason`
 **Default Value: `Spam detected: *`**

Command Description | Input Type | Accepted Parameters
--- | --- | ---
Reason that is used on antispam kick and temporary ban action | string | "text"<br>
<br>
##### ` antimessage`
 **Default Value: `Your message wasn't sent due to spam detection. Please contact the hub administration if you disagree with this decision.`**

Command Description | Input Type | Accepted Parameters
--- | --- | ---
Message that appears to user on spam occurrence | string | "text"<br>
<br>
##### ` enablesearfilt`
 **Default Value: `1`**

Command Description | Input Type | Accepted Parameters
--- | --- | ---
Search filter is enabled | bool | 0 or 1<br>
<br>
##### ` sefireason`
 **Default Value: `Forbidden search request detected: *`**

Command Description | Input Type | Accepted Parameters
--- | --- | ---
Reason that is used on search filter kick and temporary ban | string | "text"
action<br>
<br>
##### ` searfiltmsg`
 **Default Value: `Your search request is forbidden and therefore discarded: *`**

Command Description | Input Type | Accepted Parameters
--- | --- | ---
Message that appears on filtered search | string | "text"<br>
___<br>
##### ` avsearchint`
 **Default Value: `30`**

Command Description | Input Type | Accepted Parameters
--- | --- | ---
AntiVirus Search Interval in seconds | int | 1-999 <br>
<br>
##### ` avfilediff`
 **Default Value: `256`**

Command Description | Input Type | Accepted Parameters
--- | --- | ---
AntiVirus Search Interval in seconds | int | 1-999 <br><br>
<br>
##### ` avfilecount`
 **Default Value: `30`**

Command Description | Input Type | Accepted Parameters
--- | --- | ---
AntiVirus Search Interval in seconds | int | 1-999 <br><br>
<br>
##### ` avuserfree`
 **Default Value: `180`**

Command Description | Input Type | Accepted Parameters
--- | --- | ---
AntiVirus Search Interval in seconds | int | 1-999 <br><br>
<br>
##### ` avfeedverb`
 **Default Value: `2`**

Command Description | Input Type | Accepted Parameters
--- | --- | ---
AntiVirus feed message ???? | int | 1-999 <br><br>
<br>
##### ` avsendtodb`
 **Default Value: `1`**

Command Description | Input Type | Accepted Parameters
--- | --- | ---
AntiVirus ???? | int | 1-999 <br><br>
<br>
##### ` avdbloadint`
 **Default Value: `30`**

Command Description | Input Type | Accepted Parameters
--- | --- | ---
AntiVirus ??? | int | 1-999 <br><br>
<br>
##### ` avrandrequest`
 **Default Value: `1`**

Command Description | Input Type | Accepted Parameters
--- | --- | ---
AntiVirus ???? | int | 1-999 <br><br>
<br>
##### ` avsearservaddr`
 **Default Value: ` `**

Command Description | Input Type | Accepted Parameters
--- | --- | ---
AntiVirus ???? | int | 1-999 <br><br>
<br>
##### ` avsearservport`
 **Default Value: `4112`**

Command Description | Input Type | Accepted Parameters
--- | --- | ---
AntiVirus Search Bot Port | int | 1-99999 <br><br>
<br>
##### ` avdetaction`
 **Default Value: `1`**

Command Description | Input Type | Accepted Parameters
--- | --- | ---
AntiVirus Detection Action | int | 0, 1, 2 , 3 <br><br>
<br>
##### ` avkicktext`
 **Default Value: `Virus spreaders are not welcome here _ban_30d`**

Command Description | Input Type | Accepted Parameters
--- | --- | ---
AntiVirus kick message send to the user | string| "text" <br><br>
<br>
___
##### ` classnotianti`
 **Default Value: `3`**

Command Description | Input Type | Accepted Parameters
--- | --- | ---
Minimum user class to notify about antispam occurrences and actions | int | 0, 1, 2, 3, 4, 5, 10 or 11<br>
<br>
##### ` classnotiex`
 **Default Value: `3`**

Command Description | Input Type | Accepted Parameters
--- | --- | ---
Minimum user class to notify about AntiSpam Exception Occurance | int | 0, 1, 2, 3, 4, 5, 10 or 11<br>
<br>
##### ` classnotisefi`
 **Default Value: `3`**

Command Description | Input Type | Accepted Parameters
--- | --- | ---
Minimum user class to notify about Search Filter Occurance| int | 0, 1, 2, 3, 4, 5, 10 or 11<br>
<br>
##### ` classnotiav`
 **Default Value: `3`**

Command Description | Input Type | Accepted Parameters
--- | --- | ---
Minimum user class to notify about AntiVirus Occurance | int | 0, 1, 2, 3, 4, 5, 10 or 11<br>
<br>
##### ` classnotimich`
 **Default Value: `3`**

Command Description | Input Type | Accepted Parameters
--- | --- | ---
Minimum user class to notify about  MyInfo??    | int | 0, 1, 2, 3, 4, 5, 10 or 11<br>
<br>
##### ` classnotiflood`
 **Default Value: `3`**

Command Description | Input Type | Accepted Parameters
--- | --- | ---
Minimum user class to notify about Flood Occurance | int | 0, 1, 2, 3, 4, 5, 10 or 11<br>
<br>
##### ` classnotigagip`
 **Default Value: `3`**

Command Description | Input Type | Accepted Parameters
--- | --- | ---
Minimum user class to notify about  IP Gag Occurance| int | 0, 1, 2, 3, 4, 5, 10 or 11<br>
<br>
##### ` classnoticom`
 **Default Value: `5`**

Command Description | Input Type | Accepted Parameters
--- | --- | ---
Minimum user class to notify about All Command Usage    | int | 0, 1, 2, 3, 4, 5, 10 or 11<br>
<br>
##### ` classnotisay`
 **Default Value: `3`**

Command Description | Input Type | Accepted Parameters
--- | --- | ---
Minimum user class to notify about !say Command usage | int | 0, 1, 2, 3, 4, 5, 10 or 11<br>
<br>
##### ` classnotirepl`
 **Default Value: `3`**

Command Description | Input Type | Accepted Parameters
--- | --- | ---
Minimum user class to notify about Replys to the Security Bot | int | 0, 1, 2, 3, 4, 5, 10 or 11<br>
<br>
##### ` classnotikick`
 **Default Value: `3`**

Command Description | Input Type | Accepted Parameters
--- | --- | ---
Minimum user class to notify about Kick Occurances| int | 0, 1, 2, 3, 4, 5, 10 or 11<br>
<br>
##### ` classnotiban`
 **Default Value: `3`**

Command Description | Input Type | Accepted Parameters
--- | --- | ---
Minimum user class to notify about Ban Occurances| int | 0, 1, 2, 3, 4, 5, 10 or 11<br>
<br>
##### ` classnotireg`
 **Default Value: `3`**

Command Description | Input Type | Accepted Parameters
--- | --- | ---
Minimum user class to notify about User Registration Occurances | int | 0, 1, 2, 3, 4, 5, 10 or 11<br>
<br>
##### ` classnoticonfig`
 **Default Value: `5`**

Command Description | Input Type | Accepted Parameters
--- | --- | ---
Minimum user class to notify about Configuration Changes| int | 0, 1, 2, 3, 4, 5, 10 or 11<br>
<br>
##### ` classnotiredir`
 **Default Value: `5`**

Command Description | Input Type | Accepted Parameters
--- | --- | ---
Minimum user class to notify about Redirects     | int | 0, 1, 2, 3, 4, 5, 10 or 11<br>
<br>
##### ` classnotibadctm`
 **Default Value: `11`**

Command Description | Input Type | Accepted Parameters
--- | --- | ---
Minimum user class to notify about  Bad "Connect to Me" Occurances | int | 0, 1, 2, 3, 4, 5, 10 or 11<br>
<br>
##### ` classnotiunk`
 **Default Value: `3`**

Command Description | Input Type | Accepted Parameters
--- | --- | ---
Minimum user class to notify about Unknown Command Occurances | int | 0, 1, 2, 3, 4, 5, 10 or 11<br>
<br>
##### ` classnotioff`
 **Default Value: `3`**

Command Description | Input Type | Accepted Parameters
--- | --- | ---
Minimum user class to notify about Offline Message Occurances    | int | 0, 1, 2, 3, 4, 5, 10 or 11<br>
<br>
##### ` classnotiledoact`
 **Default Value: `5`**

Command Description | Input Type | Accepted Parameters
--- | --- | ---
Minimum user class to notify about Ledokol Actions  | int | 0, 1, 2, 3, 4, 5, 10 or 11<br>
<br>
##### ` classnotiprotoflood`
 **Default Value: `3`**

Command Description | Input Type | Accepted Parameters
--- | --- | ---
Minimum user class to notify about ProtoFlood Occurances  | int | 0, 1, 2, 3, 4, 5, 10 or 11<br>
<br>
##### ` classnotiauth`
 **Default Value: `3`**

Command Description | Input Type | Accepted Parameters
--- | --- | ---
Minimum user class to notify about Authenticated IP Occurances | int | 0, 1, 2, 3, 4, 5, 10 or 11<br>
<br>
##### ` classnotiwelcome`
 **Default Value: `3`**

Command Description | Input Type | Accepted Parameters
--- | --- | ---
Minimum user class to notify about  Welcome Messages| int | 0, 1, 2, 3, 4, 5, 10 or 11<br>
<br>
##### ` classnotibotpm`
 **Default Value: `3`**

Command Description | Input Type | Accepted Parameters
--- | --- | ---
Minimum user class to notify about Messages Sent to the bot | int | 0, 1, 2, 3, 4, 5, 10 or 11<br>
<br>
##### ` classnotihardban`
 **Default Value: `3`**

Command Description | Input Type | Accepted Parameters
--- | --- | ---
Minimum user class to notify about Hard Ban Occurances | int | 0, 1, 2, 3, 4, 5, 10 or 11<br>
<br>
##### ` classnotiipwatch`
 **Default Value: `10`**

Command Description | Input Type | Accepted Parameters
--- | --- | ---
Minimum user class to notify about  IP Watch Occurances| int | 0, 1, 2, 3, 4, 5, 10 or 11<br>
<br>
##### ` classnotiblist`
 **Default Value: `3`**

Command Description | Input Type | Accepted Parameters
--- | --- | ---
Minimum user class to notify about Blacklist Occurances | int | 0, 1, 2, 3, 4, 5, 10 or 11<br>
_Blacklist is a seperate Python Bot that monitors watchlists for blacklisted IPs from various sources _<br>
##### ` classnoticust`
 **Default Value: `0`**

Command Description | Input Type | Accepted Parameters
--- | --- | ---
Minimum user class to notify about setting a Custom Nick  | int | 0, 1, 2, 3, 4, 5, 10 or 11<br>
<br>
##### ` classnotipeakuc`
 **Default Value: `0`**

Command Description | Input Type | Accepted Parameters
--- | --- | ---
Minimum user class to notify about Peak User Count in Main Chat (MC) | int | 0, 1, 2, 3, 4, 5, 10 or 11<br>
<br>
##### ` classnotipeakts`
 **Default Value: `0`**

Command Description | Input Type | Accepted Parameters
--- | --- | ---
Minimum user class to notify about Peak Share Counts in Main Chat (MC) | int | 0, 1, 2, 3, 4, 5, 10 or 11<br>
<br>
___
##### ` micheck`
 **Default Value: `1`**

Command Description | Input Type | Accepted Parameters
--- | --- | ---
Forbidden MyInfo check is globally enabled | bool| 0 or 1<br>
<br>
##### ` micallall`
 **Default Value: `0`**

Command Description | Input Type | Accepted Parameters
--- | --- | ---
Make MyInfo check much more intensive | bool | 0 or 1<br>
<br>
##### ` michnick`
 **Default Value: `1`**

Command Description | Input Type | Accepted Parameters
--- | --- | ---
Forbidden **Nick** check is enabled | bool | 0 or 1<br>
<br>
##### ` michdesc`
 **Default Value: `0`**

Command Description | Input Type | Accepted Parameters
--- | --- | ---
Forbidden **Description** check is enabled | bool | 0 or 1<br>
<br>
##### ` michtag`
 **Default Value: `1`**

Command Description | Input Type | Accepted Parameters
--- | --- | ---
Forbidden **Tag** check is enabled | bool | 0 or 1<br>
<br>
##### ` michconn`
 **Default Value: `0`**

Command Description | Input Type | Accepted Parameters
--- | --- | ---
Forbidden **Connection** check is enabled | bool | 0 or 1<br>
<br>
##### ` michemail`
 **Default Value: `1`**

Command Description | Input Type | Accepted Parameters
--- | --- | ---
Forbidden **Email** check is enabled | bool | 0 or 1<br>
<br>
##### ` michshare`
 **Default Value: `0`**

Command Description | Input Type | Accepted Parameters
--- | --- | ---
Forbidden **Share** check is enabled | bool | 0 or 1<br>
<br>
##### ` michip`
 **Default Value: `0`**

Command Description | Input Type | Accepted Parameters
--- | --- | ---
Forbidden **IP** check is enabled | bool | 0 or 1<br>
<br>
##### ` michcc`
 **Default Value: `0`**

Command Description | Input Type | Accepted Parameters
--- | --- | ---
Forbidden **Country Code** check is enabled | bool | 0 or 1<br>
<br>
##### ` michdns`
 **Default Value: `0`**

Command Description | Input Type | Accepted Parameters
--- | --- | ---
Forbidden **DNS** check is enabled | bool | 0 or 1<br>
<br>
##### ` michsup`
 **Default Value: `0`**

Command Description | Input Type | Accepted Parameters
--- | --- | ---
Forbidden **???** check is enabled | bool | 0 or 1<br>
<br>
##### ` michver`
 **Default Value: `0`**

Command Description | Input Type | Accepted Parameters
--- | --- | ---
Forbidden **Client Version** check is enabled | bool | 0 or 1<br>
<br>
##### ` michfakenum`
 **Default Value: `0`**

Command Description | Input Type | Accepted Parameters
--- | --- | ---
Forbidden **Fake Share Number** check is enabled | bool | 0 or 1<br>
<br>
##### ` michfakediv`
 **Default Value: `0`**

Command Description | Input Type | Accepted Parameters
--- | --- | ---
Forbidden **???** check is enabled | bool | 0 or 1<br>
<br>
##### ` michclone`
 **Default Value: `1`**

Command Description | Input Type | Accepted Parameters
--- | --- | ---
Forbidden **Clone** check is enabled | bool | 0 or 1<br>
<br>
##### ` michsameip`
 **Default Value: `1`**

Command Description | Input Type | Accepted Parameters
--- | --- | ---
Forbidden **Same IP** check is enabled | bool | 0 or 1<br>
<br>
##### ` minickmessage`
 **Default Value: `Forbidden nick detected: *`**

Command Description | Input Type | Accepted Parameters
--- | --- | ---
Forbidden ** ** message | string | "text"<br>
<br>
##### ` midescmessage`
 **Default Value: `Forbidden description detected: *`**

Command Description | Input Type | Accepted Parameters
--- | --- | ---
Forbidden **Description** message  | int | "text"<br>
<br>
##### ` mitagmessage`
 **Default Value: `Forbidden tag detected: *`**

Command Description | Input Type | Accepted Parameters
--- | --- | ---
Forbidden **Tag** message  | int | "text"<br>
<br>
##### ` miconnmessage`
 **Default Value: `Forbidden connection type detected: *`**

Command Description | Input Type | Accepted Parameters
--- | --- | ---
Forbidden **Connection** message  | int | "text"<br>
<br>
##### ` miemailmessage`
 **Default Value: `Forbidden email detected: *`**

Command Description | Input Type | Accepted Parameters
--- | --- | ---
Forbidden **Email** message  | int | "text"<br>
<br>
##### ` misharemessage`
 **Default Value: `Forbidden share size detected: *`**

Command Description | Input Type | Accepted Parameters
--- | --- | ---
Forbidden **Share** message  | int | "text"<br>
<br>
##### ` miipmessage`
 **Default Value: `Forbidden IP address detected: *`**

Command Description | Input Type | Accepted Parameters
--- | --- | ---
Forbidden **IP** message  | int | "text"<br>
<br>
##### ` miccmessage`
 **Default Value: `Forbidden country code detected: *`**

Command Description | Input Type | Accepted Parameters
--- | --- | ---
Forbidden **Country Code** message  | int | "text"<br>
<br>
##### ` midnsmessage`
 **Default Value: `Forbidden DNS detected: *`**

Command Description | Input Type | Accepted Parameters
--- | --- | ---
Forbidden **DNS** message  | int | "text"<br>
<br>
##### ` misupmessage`
 **Default Value: `Forbidden client supports detected: *`**

Command Description | Input Type | Accepted Parameters
--- | --- | ---
Forbidden **???** message  | int | "text"<br>
<br>
##### ` mivermessage`
 **Default Value: `Forbidden NMDC version detected: *`**

Command Description | Input Type | Accepted Parameters
--- | --- | ---
Forbidden **Version** message  | int | "text"<br>
<br>
##### ` mifakemessage`
 **Default Value: `Fake share detected: *`**

Command Description | Input Type | Accepted Parameters
--- | --- | ---
Forbidden **Fake Share** message  | int | "text"<br>
<br>
##### ` miclonemessage`
 **Default Value: `Clone of yourself detected: *`**

Command Description | Input Type | Accepted Parameters
--- | --- | ---
Forbidden **Clone** message  | int | "text"<br>
<br>
##### ` misameipmessage`
 **Default Value: `Connection from same IP detected: *`**

Command Description | Input Type | Accepted Parameters
--- | --- | ---
Forbidden **Same IP** message  | int | "text"<br>
<br>
##### ` mitbantime`
 **Default Value: `3h`**

Command Description | Input Type | Accepted Parameters
--- | --- | ---
Temporary ban time for a bad MyInfo occurrence | string | #s, #m, #h, #d, #w #M or #y where # represents a number<br>
<br>
##### ` miclonekicktime`
 **Default Value: `30m`**

Command Description | Input Type | Accepted Parameters
--- | --- | ---
Kick time for a Detected Clone | string | #s, #m, #h, #d, #w #M or #y where # represents a number<br><br>
<br>
##### ` kickunkusers`
 **Default Value: `0`**

Command Description | Input Type | Accepted Parameters
--- | --- | ---
Kick users who send unknown garbage protocol commands | bool | 0 or 1<br>
<br>
##### ` unkbeforelogin`
 **Default Value: `0`**

Command Description | Input Type | Accepted Parameters
--- | --- | ---
 ??| ?? | ??<br>
<br>
##### ` unktbantime`
 **Default Value: `3h`**

Command Description | Input Type | Accepted Parameters
--- | --- | ---
Temporary ban time for users who send unknown garbage protocol commands | int | #s, #m, #h, #d, #w #M or #y where # represents a number<br>
<br>
##### ` unkkickreason`
 **Default Value: `Unknown protocol command detected from your client: *`**

Command Description | Input Type | Accepted Parameters
--- | --- | ---
Reason on unknown protocol command kick | string | "text"<br>
<br>
<br>
<br>
##### ` authrunning`
 **Default Value: `0`**

Command Description | Input Type | Accepted Parameters
--- | --- | ---
User IP authorization is enabled | int | 0 or 1<br>
<br>
##### ` authmessage`
 **Default Value: `Your IP doesn't match the authorization IP set for your nick.`**

Command Description | Input Type | Accepted Parameters
--- | --- | ---
Message on unauthorized connection | string | Text<br>
<br>
##### ` regnewpubenable`
 **Default Value: `1`**

Command Description | Input Type | Accepted Parameters
--- | --- | ---
Enable a message for a newly registered Class 1 user <br>
<br>
##### ` regnewpubmsgreg`
 **Default Value: `Welcome our New Member: <nick>`**

Command Description | Input Type | Accepted Parameters
--- | --- | ---
Enable a message for a newly registered Class 1 (Reg) user <br>
<br>
##### ` regnewpubmsgvip`
 **Default Value: ` Welcome our New Member: <nick>`

Command Description | Input Type | Accepted Parameters
--- | --- | ---
Enable a message for a newly registered Class 2 (VIP) user <br>
<br>
##### ` regnewpubmsgop`
 **Default Value: ` Welcome our New Member: <nick>`

Command Description | Input Type | Accepted Parameters
--- | --- | ---
Enable a message for a newly registered Class 3 (Op) user <br>
<br>
##### ` regnewpubmsgcheef`
 **Default Value: ` Welcome our New Member: <nick>`

Command Description | Input Type | Accepted Parameters
--- | --- | ---
Enable a message for a newly registered Class 4 (Cheef) user <br>
<br>
##### ` regnewpubmsgadmin`
 **Default Value: ` Welcome our New Member: <nick>`

Command Description | Input Type | Accepted Parameters
--- | --- | ---
Enable a message for a newly registered Class 5 (Admin) user <br>
<br>
##### ` regnewpubmsgmaster`
 **Default Value: ` Welcome our New Member: <nick>`

Command Description | Input Type | Accepted Parameters
--- | --- | ---
Enable a message for a newly registered Class 10 (Master) user <br>
<br>
##### ` regkickaction`
 **Default Value: `1`**

Command Description | Input Type | Accepted Parameters
--- | --- | ---
Action on kick of a registered user | int | 0, 1 or 2<br>
<br>
##### ` regmechatcnt`
 **Default Value: `0`**

Command Description | Input Type | Accepted Parameters
--- | --- | ---
Reports registered user count to Main Chat (MC)<br>
<br>
##### ` regmeuptime`
 **Default Value: `0.5`**

Command Description | Input Type | Accepted Parameters
--- | --- | ---
Amount of Time the regme count has been active | ?? | ??<br>
<br>
##### ` searchuptime`
 **Default Value: `0`**

Command Description | Input Type | Accepted Parameters
--- | --- | ---
Amount of Time the Search Monitor has been active<br>
<br>
##### ` searuptimeact`
 **Default Value: `0`**

Command Description | Input Type | Accepted Parameters
--- | --- | ---
Search Uptime Action | | <br>
<br>
##### ` showuseruptime`
 **Default Value: `1`**

Command Description | Input Type | Accepted Parameters
--- | --- | ---
Shows the User Uptime in Main Chat (MC) | bool | 0 or 1<br>
<br>

##### ` custnickclass`
 **Default Value: `3`**

Command Description | Input Type | Accepted Parameters
--- | --- | ---
Minimum class that is allowed to use the custom nick command | int | 0, 1, 2, 3, 4, 5, 10 or 11<br>
<br>
##### ` custlistclass`
 **Default Value: `0`**

Command Description | Input Type | Accepted Parameters
--- | --- | ---
Minimum class that is allowed to view the custom nick list | int | 0, 1, 2, 3, 4, 5, 10 or 11<br>
<br>
##### ` custmaxlen`
 **Default Value: `64`**

Command Description | Input Type | Accepted Parameters
--- | --- | ---
Maximum length for a custom nick | int | 3 to 64<br>
<br>
##### ` savecustnicks`
 **Default Value: `1`**

Command Description | Input Type | Accepted Parameters
--- | --- | ---
Save custom nicks when user logs out, hub is restarted, script is unloaded, or the feature is disabled | int | 0 or 1<br>
<br>
##### ` opkeyclass`
 **Default Value: `11`**

Command Description | Input Type | Accepted Parameters
--- | --- | ---
Minimum class to appear in the user list as an operator | int | 0, 1, 2, 3, 4, 5, 10 or 11<br>
_Note: User only appears as an operator in the user list. This does not override other configured class values_<br>
##### ` opkeyshare`
 **Default Value: `0`**

Command Description | Input Type | Accepted Parameters
--- | --- | ---
Operator Share Value | int | 0-999999999999<br>
This grants a key to any user registered or not a key if they share more than the set value.  Values are in Gigabytes
<br>
##### ` opkeyself`
 **Default Value: `11`**

Command Description | Input Type | Accepted Parameters
--- | --- | ---
?? | ?? | ???<br>
<br>
##### ` enablevipkick`
 **Default Value: `0`**

Command Description | Input Type | Accepted Parameters
--- | --- | ---
Enables Class 2 (VIP) users to kick users equal or below their class | bool | 0 or 1<br>
<br>
##### ` votekickclass`
 **Default Value: `11`**

Command Description | Input Type | Accepted Parameters
--- | --- | ---
Class enabled to use the vote kick function | int | 0, 1, 2, 3, 4, 5, 10 or 11<br>
<br>
##### ` votekickcount`
 **Default Value: `5`**

Command Description | Input Type | Accepted Parameters
--- | --- | ---
Number of votes before a user is kicked from the hub | int | 0-9<br>
<br>
##### ` reluseclass`
 **Default Value: `0`**

Command Description | Input Type | Accepted Parameters
--- | --- | ---
Minimum class that is allowed to use the Release List | int | 0, 1, 2, 3, 4, 5, 10 or 11<br>
<br>
##### ` relmodclass`
 **Default Value: `3`**

Command Description | Input Type | Accepted Parameters
--- | --- | ---
Minimum class that is allowed to modify the Release List | int | 0, 1, 2, 3, 4, 5, 10 or 11<br><br>
<br>
##### ` welcomeclass`
 **Default Value: `3`**

Command Description | Input Type | Accepted Parameters
--- | --- | ---
Minimum class that is allowed to use the Welcome Messages | int | 0, 1, 2, 3, 4, 5, 10 or 11<br>
<br>
##### ` offmsgclass`
 **Default Value: `3`**

Command Description | Input Type | Accepted Parameters
--- | --- | ---
Minimum class that is allowed to use Offline Messenger | int | 0, 1, 2, 3, 4, 5, 10 or 11<br>
<br>
##### ` Main Chat (MC)histclass`
 **Default Value: `0`**

Command Description | Input Type | Accepted Parameters
--- | --- | ---
Minimum class that is allowed to view Main Chat History | int | 0, 1, 2, 3, 4, 5, 10 or 11<br><br>
<br>
##### ` chatmodeclass`
 **Default Value: `3`**

Command Description | Input Type | Accepted Parameters
--- | --- | ---
Minimum class that is allowed to use the Chat Mode Function | int | 0, 1, 2, 3, 4, 5, 10 or 11<br><br>
<br>
##### ` sayclass`
 **Default Value: `3`**

Command Description | Input Type | Accepted Parameters
--- | --- | ---
Minimum operator class that is allowed to use Say Command | int | 3, 4, 5, 10 or 11<br>
<br>
##### ` clearclass`
 **Default Value: `3`**

Command Description | Input Type | Accepted Parameters
--- | --- | ---
Minimum class that is allowed to Clear Main Chat| int | 0, 1, 2, 3, 4, 5, 10 or 11<br><br>
<br>
##### ` chatrunning`
 **Default Value: `1`**

Command Description | Input Type | Accepted Parameters
--- | --- | ---
Chatroom feature is enabled | bool | 0 or 1<br>
<br>
##### ` ccroomrunning`
 **Default Value: `0`**

Command Description | Input Type | Accepted Parameters
--- | --- | ---
Country Code Based Chatrooms are created when a new user from a CC enters in the hub | bool | 0 or 1<br>
<br>
##### ` ccroomstyle`
 **Default Value: `# <cc>`**

Command Description | Input Type | Accepted Parameters
--- | --- | ---
Country Code Style to Display in the User List | string | text<br>
_These inputs are typically variables used by the hub to display certian text._<br>
##### ` ccroomautocls`
 **Default Value: `3`**

Command Description | Input Type | Accepted Parameters
--- | --- | ---
Clears the unused Country Code Chatrooms when no users exist for a particular country<br>
<br>
##### ` ccroommancls`
 **Default Value: `3`**

Command Description | Input Type | Accepted Parameters
--- | --- | ---
?? | ?? | ??<br>
<br>
##### ` roomusernotify`
 **Default Value: `1`**

Command Description | Input Type | Accepted Parameters
--- | --- | ---
Notify chatroom Users when a new user enters the room<br>
<br>
##### ` chathistlimit`
 **Default Value: `300`**

Command Description | Input Type | Accepted Parameters
--- | --- | ---
Chat History Limit | int| 0-999<br>
<br>
##### ` chathistbotmsg`
 **Default Value: `1`**

Command Description | Input Type | Accepted Parameters
--- | --- | ---
Chat History Bot Message | bool | 0 or 1<br>
<br>
##### ` chathistipclass`
 **Default Value: `11`**

Command Description | Input Type | Accepted Parameters
--- | --- | ---
?? | ?? | <br>
<br>
##### ` remrunning`
 **Default Value: `1`**

Command Description | Input Type | Accepted Parameters
--- | --- | ---
Reminder feature is enabled | bool | 0 or 1<br>
<br>
##### ` trigrunning`
 **Default Value: `0`**

Command Description | Input Type | Accepted Parameters
--- | --- | ---
Trigger feature is enabled | bool | 0 or 1<br>
<br>
##### ` replrunning`
 **Default Value: `1`**

Command Description | Input Type | Accepted Parameters
--- | --- | ---
Replace feature is enabled | bool | 0 or 1<br>
<br>
##### ` replprotect`
 **Default Value: `0`**

Command Description | Input Type | Accepted Parameters
--- | --- | ---
Replacer Protect | int | 0 or 1<br>
<br>
##### ` resprunning`
 **Default Value: `1`**

Command Description | Input Type | Accepted Parameters
--- | --- | ---
Chat Responder feature is enabled | int | 0 or 1<br>
<br>
##### ` respdelay`
 **Default Value: `1`**

Command Description | Input Type | Accepted Parameters
--- | --- | ---
Amount of time in **seconds** before the responder sends the message <br>
<br>
##### ` newsclass`
 **Default Value: `0`**

Command Description | Input Type | Accepted Parameters
--- | --- | ---
Minimum class to use the Hub News | int | 0, 1, 2, 3, 4, 5, 10 or 11<br>
<br>
##### ` newsautolines`
 **Default Value: `0`**

Command Description | Input Type | Accepted Parameters
--- | --- | ---
Number of Lines to display when the Hub news is automatically triggered on Connection<br>
<br>
##### ` chatrankclass`
 **Default Value: `1`**

Command Description | Input Type | Accepted Parameters
--- | --- | ---
Minimum class to use chat ranks | int | 0, 1, 2, 3, 4, 5, 10 or 11<br>
<br>
##### ` sharerankclass`
 **Default Value: `1`**

Command Description | Input Type | Accepted Parameters
--- | --- | ---
Minimum class to use share ranks | int | 0, 1, 2, 3, 4, 5, 10 or 11<br>
<br>
##### ` shareranmin`
 **Default Value: `500`**

Command Description | Input Type | Accepted Parameters
--- | --- | ---
Minimum share in GB to use share ranks | int | 1 to 1024<br>
<br>
##### ` oprankclass`
 **Default Value: `3`**

Command Description | Input Type | Accepted Parameters
--- | --- | ---
Minimum class to use operator ranks | int | 0, 1, 2, 3, 4, 5, 10 or 11<br>
<br>
##### ` searrankclass`
 **Default Value: `3`**

Command Description | Input Type | Accepted Parameters
--- | --- | ---
Minimum class to use Search Ranks | int | 0, 1, 2, 3, 4, 5, 10 or 11<br><br>
<br>
##### ` wordrankclass`
 **Default Value: `3`**

Command Description | Input Type | Accepted Parameters
--- | --- | ---
Minimum class to use Word Ranks | int | 0, 1, 2, 3, 4, 5, 10 or 11<br>
<br>
##### ` wordranmin`
 **Default Value: `5`**

Command Description | Input Type | Accepted Parameters
--- | --- | ---
Minimum length of a word to use in Word Ranks | int | 1 to 25<br>
<br>
##### ` wordranmax`
 **Default Value: `25`**

Command Description | Input Type | Accepted Parameters
--- | --- | ---
Maximum length of a word to use in Word Ranks | int | 1 to 100<br>
<br>
##### ` ranklimit`
 **Default Value: `25`**

Command Description | Input Type | Accepted Parameters
--- | --- | ---
Number of Users to use for Rank Lists | int | 1 to 999<br>
<br>
##### ` ccstatsclass`
 **Default Value: `0`**

Command Description | Input Type | Accepted Parameters
--- | --- | ---
Minimum class to use Country Code Stats | int | 0, 1, 2, 3, 4, 5, 10 or 11<br>
<br>
##### ` savecchistory`
 **Default Value: `0`**

Command Description | Input Type | Accepted Parameters
--- | --- | ---
Enable/Disable Saving of the Country Code Ranks<br>
<br>
<br>
<br>
##### ` histlimit`
 **Default Value: `500`**

Command Description | Input Type | Accepted Parameters
--- | --- | ---
Maximum number of messages that can be stored for chat history | int | 0 to 999<br>
<br>
##### ` histbotmsg`
 **Default Value: `1`**

Command Description | Input Type | Accepted Parameters
--- | --- | ---
Log messages written from bot | bool | 0 or 1<br>
<br>
##### ` histautolines`
 **Default Value: `15`**

Command Description | Input Type | Accepted Parameters
--- | --- | ---
Number of Main Chat (MC) lines to automatically send on connect | int | 0 to 100<br>
<br>
##### ` ophistautolines`
 **Default Value: `0`**

Command Description | Input Type | Accepted Parameters
--- | --- | ---
Number of lines to display automatically on connection for Operator Chat history | int | 0 - 999<br>
<br>
##### ` histautolinemax`
 **Default Value: `256`**

Command Description | Input Type | Accepted Parameters
--- | --- | ---
Maximum number of lines to display for automatic chat history| int | 0 - 999<br>
<br>
##### ` histautonewlinedel`
 **Default Value: `1`**

Command Description | Input Type | Accepted Parameters
--- | --- | ---
??? | ??? | ???<br>
<br>
##### ` histshowipclass`
 **Default Value: `5`**

Command Description | Input Type | Accepted Parameters
--- | --- | ---
Minimum Class to Display IP in chat history | int |  0, 1, 2, 3, 4, 5, 10 or 11<br>
<br>
##### ` autoupdcheck`
 **Default Value: `24`**

Command Description | Input Type | Accepted Parameters
--- | --- | ---
Number of minutes to automaticly check for Ledokol Update | int | 0-99<br>
<br>
##### ` addspecialver`
 **Default Value: `0`**

Command Description | Input Type | Accepted Parameters
--- | --- | ---
Add Special Version to the Ledokol Bot | bool | 0 or 1<br>
<br>
##### ` addledobot`
 **Default Value: `0`**

Command Description | Input Type | Accepted Parameters
--- | --- | ---
Add Ledokol Bot to user list | int | 0 or 1<br>
<br>
##### ` ledobotnick`
 **Default Value: `#Ledokol`**

Command Description | Input Type | Accepted Parameters
--- | --- | ---
Nick of Ledokol bot | int | Text<br>
<br>
##### ` ledobotmail`
 **Default Value: ` `**

Command Description | Input Type | Accepted Parameters
--- | --- | ---
Ledokol bot Email| string | "text"<br>
<br>
##### ` ledobotsize`
 **Default Value: `-1`**

Command Description | Input Type | Accepted Parameters
--- | --- | ---
Ledokol bot Share Size| string | "text"<br>
<br>
##### ` useextrafeed`
 **Default Value: `0`**

Command Description | Input Type | Accepted Parameters
--- | --- | ---
Use another feed room instead of Ledokol bot or operators chat | bool | 0 or 1<br>
<br>
##### ` extrafeednick`
 **Default Value: `# Feed`**

Command Description | Input Type | Accepted Parameters
--- | --- | ---
The nick of the extra feed room | string | "text"<br>
<br>
##### ` timebotint`
 **Default Value: `0`**

Command Description | Input Type | Accepted Parameters
--- | --- | ---
Time interval in **seconds** | int | 0 to 86400<br>
<br>
##### ` timebotnick`
 **Default Value: `# %d/%m %H:%M`**

Command Description | Input Type | Accepted Parameters
--- | --- | ---
Defines how time bot nick will look | string | "text"<br>
_This Command uses LUA time variables to display the time in the user list _<br>
##### ` fasttimebot`
 **Default Value: `0`**

Command Description | Input Type | Accepted Parameters
--- | --- | ---
Enables the time Bot to update the time more quickly thus is cost more resources on the server | bool | 0 or 1<br>
<br>
##### ` srvtimediff`
 **Default Value: `0`**

Command Description | Input Type | Accepted Parameters
--- | --- | ---
Server time zone difference in seconds | int | -43200 to 43200<br>
<br>
##### ` longdateformat`
 **Default Value: `%Y-%m-%d`**

Command Description | Input Type | Accepted Parameters
--- | --- | ---
Defines the display for the Long Date format<br>
<br>
##### ` dateformat`
 **Default Value: `%d/%m`**

Command Description | Input Type | Accepted Parameters
--- | --- | ---
Date format to use throughout the script and database | string | "text"<br>
<br>
##### ` timeformat`
 **Default Value: `%H:%M`**

Command Description | Input Type | Accepted Parameters
--- | --- | ---
Time format to use throughout the script and database | string | "text"<br>
<br>
##### ` shrtuptimefmt`
 **Default Value: `%s:%s:%s:%s:%s`**

Command Description | Input Type | Accepted Parameters
--- | --- | ---
??? Format for ??? | string| "text"<br>
<br>
##### ` statscollint`
 **Default Value: `0`**

Command Description | Input Type | Accepted Parameters
--- | --- | ---
<br>
<br>
##### ` userrecmsg`
 **Default Value: `New user record since <shortdate>: <old> -> <new>`**

Command Description | Input Type | Accepted Parameters
--- | --- | ---
<br>
<br>
##### ` sharerecmsg`
 **Default Value: `New share record since <shortdate>: <old> -> <new>`**

Command Description | Input Type | Accepted Parameters
--- | --- | ---
<br>
<br>
<br>
<br>
##### ` rolltopicint`
 **Default Value: `0`**

Command Description | Input Type | Accepted Parameters
--- | --- | ---
<br>
<br>
##### ` rolltopicspace`
 **Default Value: `5`**

Command Description | Input Type | Accepted Parameters
--- | --- | ---
<br>
<br>
##### ` showtopicowner`
 **Default Value: `1`**

Command Description | Input Type | Accepted Parameters
--- | --- | ---
<br>
<br>
<br>
<br>
##### ` chatantiflood`
 **Default Value: `1`**

Command Description | Input Type | Accepted Parameters
--- | --- | ---
<br>
<br>
##### ` chatfloodallcount`
 **Default Value: `15`**

Command Description | Input Type | Accepted Parameters
--- | --- | ---
<br>
<br>
##### ` chatfloodallint`
 **Default Value: `10`**

Command Description | Input Type | Accepted Parameters
--- | --- | ---
<br>
<br>
##### ` chatfloodonecount`
 **Default Value: `10`**

Command Description | Input Type | Accepted Parameters
--- | --- | ---
<br>
<br>
##### ` chatfloodoneint`
 **Default Value: `120`**

Command Description | Input Type | Accepted Parameters
--- | --- | ---
<br>
<br>
##### ` chatfloodcount`
 **Default Value: `10`**

Command Description | Input Type | Accepted Parameters
--- | --- | ---
<br>
<br>
##### ` chatfloodint`
 **Default Value: `5`**

Command Description | Input Type | Accepted Parameters
--- | --- | ---
<br>
<br>
##### ` chatfloodaction`
 **Default Value: `0`**

Command Description | Input Type | Accepted Parameters
--- | --- | ---
<br>
<br>
##### ` chatfloodcmdgag`
 **Default Value: `0`**

Command Description | Input Type | Accepted Parameters
--- | --- | ---
<br>
<br>
##### ` ipconantiflint`
 **Default Value: `0`**

Command Description | Input Type | Accepted Parameters
--- | --- | ---
<br>
<br>
##### ` enablehardban`
 **Default Value: `0`**

Command Description | Input Type | Accepted Parameters
--- | --- | ---
<br>
<br>
##### ` useblacklist`
 **Default Value: `0`**

Command Description | Input Type | Accepted Parameters
--- | --- | ---
<br>
<br>
<br>
<br>
##### ` protofloodctMain Chat (MC)nt`
 **Default Value: `0`**

Command Description | Input Type | Accepted Parameters
--- | --- | ---
<br>
<br>
##### ` protofloodctmint`
 **Default Value: `10`**

Command Description | Input Type | Accepted Parameters
--- | --- | ---
<br>
<br>
##### ` protofloodctmact`
 **Default Value: `0`**

Command Description | Input Type | Accepted Parameters
--- | --- | ---
<br>
<br>
<br>
<br>
##### ` enableuserlog`
 **Default Value: `1`**

Command Description | Input Type | Accepted Parameters
--- | --- | ---
<br>
<br>
##### ` ulogautoclean`
 **Default Value: `30`**

Command Description | Input Type | Accepted Parameters
--- | --- | ---
<br>
<br>
##### ` logallmyinfos`
 **Default Value: `1`**

Command Description | Input Type | Accepted Parameters
--- | --- | ---
<br>
<br>
##### ` enableipwatch`
 **Default Value: `1`**

Command Description | Input Type | Accepted Parameters
--- | --- | ---
<br>
<br>
<br>
<br>
##### ` chatcodeon`
 **Default Value: `0`**

Command Description | Input Type | Accepted Parameters
--- | --- | ---
<br>
<br>
##### ` chatcodeflag`
 **Default Value: `0`**

Command Description | Input Type | Accepted Parameters
--- | --- | ---
<br>
<br>
##### ` codemaxclass`
 **Default Value: `2`**

Command Description | Input Type | Accepted Parameters
--- | --- | ---
<br>
<br>
##### ` codelength`
 **Default Value: `4`**

Command Description | Input Type | Accepted Parameters
--- | --- | ---
<br>
<br>
##### ` codecharlist`
 **Default Value: `AaBbCcDdEeFfGgHhIiJjKkLlMmNnOoPpQqRrSsTtUuVvWwXxYyZz123456789`**

Command Description | Input Type | Accepted Parameters
--- | --- | ---
<br>
<br>
##### ` codecharsep`
 **Default Value: ` `**

Command Description | Input Type | Accepted Parameters
--- | --- | ---
<br>
<br>
##### ` codetext`
 **Default Value: `Please specify chat security code: <code>`**

Command Description | Input Type | Accepted Parameters
--- | --- | ---
<br>
<br>
##### ` pmminclass`
 **Default Value: `0`**

Command Description | Input Type | Accepted Parameters
--- | --- | ---
<br>
<br>
<br>
<br>
##### ` ctmminclass`
 **Default Value: `1`**

Command Description | Input Type | Accepted Parameters
--- | --- | ---
<br>
<br>
##### ` ctmmsginterval`
 **Default Value: `300`**

Command Description | Input Type | Accepted Parameters
--- | --- | ---
<br>
<br>
##### ` ctmblockmsg`
 **Default Value: `You aren't allowed to connect to other users.`**

Command Description | Input Type | Accepted Parameters
--- | --- | ---
<br>
<br>
<br>
<br>
##### ` instusermenu`
 **Default Value: `0`**

Command Description | Input Type | Accepted Parameters
--- | --- | ---
<br>
<br>
##### ` instrcmenu`
 **Default Value: `0`**

Command Description | Input Type | Accepted Parameters
--- | --- | ---
<br>
<br>
##### ` usermenuname`
 **Default Value: `.:: Ledokol menu`**

Command Description | Input Type | Accepted Parameters
--- | --- | ---
<br><br>

Variable | Type | Default
--- | --- | ---
`enablecmdlog` | int | 0
--- | --- | ---
Description | Value
--- | --- | ---
Disabled | 0
--- | --- | ---
Log operator commands | 1
--- | --- | ---
Log operator and user commands | 2
<br><br>

##### ` funrandoMain Chat (MC)hat`
 **Default Value: `0`**

Command Description | Input Type | Accepted Parameters
--- | --- | ---
Fun random nick chat is enabled | int | 0 or 1 <br>
<br>
##### ` useripsupport`
 **Default Value: `1`**

Command Description | Input Type | Accepted Parameters
--- | --- | ---
<br>
<br>
##### ` useripinchat`
 **Default Value: `0`**

Command Description | Input Type | Accepted Parameters
--- | --- | ---
Show user IP in chat | int | 0 or 1 <br>
<br>
##### ` tolowcharcase`
 **Default Value: `0`**

Command Description | Input Type | Accepted Parameters
--- | --- | ---
<br>
<br>
##### ` translitmode`
 **Default Value: `0`**

Command Description | Input Type | Accepted Parameters
--- | --- | ---
<br>
<br>
##### ` langfileprefix`
 **Default Value: ` `**

Command Description | Input Type | Accepted Parameters
--- | --- | ---
Prefix for translation file | int | <br>
<br>

