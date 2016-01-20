# Ledokol Configuration
## Default Ledokol Configuration
Below are the default configuration values for Ledokol, the configuration descriptions and the accepted configuration values. 
### Configuration Notes
_Where a text or string value is required "quoted text" is required when submitting the command through the hubs command line._
_Set any class variable to 11 to disable the function._
_Make sure that everything equivalent and above scanbelowclass are trusted classes._
_0 means disabled and 1 means enabled in 0 or 1 variables._
_All changes takes effect immediately, no restart is required._
_Read here about asterisk support._
_Some variables can be set to empty values, which allows for example the possibility of permanent ban._

***
##### ` mincommandclass = 4 `<br>
Command Description | Input Type | Accepted Parameters
--- | --- | ---
Minimum operator class that can use Ledokol operator commands | int | 3, 4, 5 or 10<br>
<br>
##### ` minusrcommandclass = 0 `<br>
Command Description | Input Type | Accepted Parameters
--- | --- | ---
Minimum user class that can use Ledokol user commands | int | 0, 1, 2, 3, 4, 5 or 10<br>
<br>
##### ` commandstopm = 1 `<br>
Command Description | Input Type | Accepted Parameters
--- | --- | ---
Ledokol command output destination is PM | bool | 0 or 1<br>
<br>
##### ` scanbelowclass = 3 `<br>
Command Description | Input Type | Accepted Parameters
--- | --- | ---
Class below this will be scanned for different actions that are enabled | int | 1, 2, 3, 4, 5 or 10<br>
<br>
##### ` thirdacttime = 1d `<br>
Command Description | Input Type | Accepted Parameters
--- | --- | ---
Temporary ban time for 3rd action | int | #s, #m, #h, #d, #w #M or #y where # represents a number<br>
<br>
##### ` seventhacttime =  `<br>
Command Description | Input Type | Accepted Parameters
--- | --- | ---
Temporary ban time for 7th action | int | #s, #m, #h, #d, #w #M or #y where # represents a number<br>
<br>
##### ` sixthactaddr = "nemesis.te-home.net" `<br>
Command Description | Input Type | Accepted Parameters
--- | --- | ---
Redirect address for 6th action | int | Hub address<br>
<br>
##### ` ninthactrepmsg = Sorry. I won't be spamming this hub again. `<br>
Command Description | Input Type | Accepted Parameters
--- | --- | ---
<br>
##### ` enableantispam = 1 `<br>
Command Description | Input Type | Accepted Parameters
--- | --- | ---
Antispam is enabled | int | 0 or 1<br>
<br>
##### ` antispamdebug = 0 `<br>
Command Description | Input Type | Accepted Parameters
--- | --- | ---
Antispam is DeBug enabled | int | 0 or 1<br>
<br>
##### ` antibelowclass = 2 `<br>
Command Description | Input Type | Accepted Parameters
--- | --- | ---
<br>
<br>
##### ` allowspamtoops = 0 `<br>
Command Description | Input Type | Accepted Parameters
--- | --- | ---
<br>
<br>
##### ` checkcmdspam = 1 `<br>
Command Description | Input Type | Accepted Parameters
--- | --- | ---
<br>
<br>
##### ` antikreason = Spam detected: * `<br>
Command Description | Input Type | Accepted Parameters
--- | --- | ---
Reason that is used on antispam kick and temporary ban action ::"text"<br>
<br>
##### ` antimessage = Your message wasn't sent due to spam detection. Please contact the hub administration if you disagree with this decision. `<br>
Command Description | Input Type | Accepted Parameters
--- | --- | ---
Message that appears to user on spam occurrence | int | Text<br>
<br>
<br>
<br>
##### ` enablesearfilt = 1 `<br>
Command Description | Input Type | Accepted Parameters
--- | --- | ---
Search filter is enabled | int | 0 or 1<br>
<br>
##### ` sefireason = Forbidden search request detected: * `<br>
Command Description | Input Type | Accepted Parameters
--- | --- | ---
Reason that is used on search filter kick and temporary ban
action<br>
<br>
##### ` searfiltmsg = Your search request is forbidden and therefore discarded: * `<br>
Command Description | Input Type | Accepted Parameters
--- | --- | ---
Message that appears on filtered search<br>
<br>
<br>
<br>
##### ` avsearchint = 30 `<br>
Command Description | Input Type | Accepted Parameters
--- | --- | ---
<br>
<br>
##### ` avfilediff = 256 `<br>
Command Description | Input Type | Accepted Parameters
--- | --- | ---
<br>
<br>
##### ` avfilecount = 30 `<br>
Command Description | Input Type | Accepted Parameters
--- | --- | ---
<br>
<br>
##### ` avuserfree = 180 `<br>
Command Description | Input Type | Accepted Parameters
--- | --- | ---
<br>
<br>
##### ` avfeedverb = 2 `<br>
Command Description | Input Type | Accepted Parameters
--- | --- | ---
<br>
<br>
##### ` avsendtodb = 1 `<br>
Command Description | Input Type | Accepted Parameters
--- | --- | ---
<br>
<br>
##### ` avdbloadint = 30 `<br>
Command Description | Input Type | Accepted Parameters
--- | --- | ---
<br>
<br>
##### ` avrandrequest = 1 `<br>
Command Description | Input Type | Accepted Parameters
--- | --- | ---
<br>
<br>
##### ` avsearservaddr =  `<br>
Command Description | Input Type | Accepted Parameters
--- | --- | ---
<br>
<br>
##### ` avsearservport = 4112 `<br>
Command Description | Input Type | Accepted Parameters
--- | --- | ---
<br>
<br>
##### ` avdetaction = 1 `<br>
Command Description | Input Type | Accepted Parameters
--- | --- | ---
<br>
<br>
##### ` avkicktext = Virus spreaders are not welcome here _ban_30d `<br>
Command Description | Input Type | Accepted Parameters
--- | --- | ---
<br>
<br>
<br>
<br>
##### ` classnotianti = 3 `<br>
Command Description | Input Type | Accepted Parameters
--- | --- | ---
Minimum user class to notify about antispam occurrences and actions | int | 0, 1, 2, 3, 4, 5, 10 or 11<br>
<br>
##### ` classnotiex = 3 `<br>
Command Description | Input Type | Accepted Parameters
--- | --- | ---
Minimum user class to notify about      | int | 0, 1, 2, 3, 4, 5, 10 or 11<br>
<br>
##### ` classnotisefi = 3 `<br>
Command Description | Input Type | Accepted Parameters
--- | --- | ---
Minimum user class to notify about      | int | 0, 1, 2, 3, 4, 5, 10 or 11<br>
<br>
##### ` classnotiav = 3 `<br>
Command Description | Input Type | Accepted Parameters
--- | --- | ---
Minimum user class to notify about      | int | 0, 1, 2, 3, 4, 5, 10 or 11<br>
<br>
##### ` classnotimich = 3 `<br>
Command Description | Input Type | Accepted Parameters
--- | --- | ---
Minimum user class to notify about      | int | 0, 1, 2, 3, 4, 5, 10 or 11<br>
<br>
##### ` classnotiflood = 3 `<br>
Command Description | Input Type | Accepted Parameters
--- | --- | ---
Minimum user class to notify about      | int | 0, 1, 2, 3, 4, 5, 10 or 11<br>
<br>
##### ` classnotigagip = 3 `<br>
Command Description | Input Type | Accepted Parameters
--- | --- | ---
Minimum user class to notify about      | int | 0, 1, 2, 3, 4, 5, 10 or 11<br>
<br>
##### ` classnoticom = 5 `<br>
Command Description | Input Type | Accepted Parameters
--- | --- | ---
Minimum user class to notify about      | int | 0, 1, 2, 3, 4, 5, 10 or 11<br>
<br>
##### ` classnotisay = 3 `<br>
Command Description | Input Type | Accepted Parameters
--- | --- | ---
Minimum user class to notify about      | int | 0, 1, 2, 3, 4, 5, 10 or 11<br>
<br>
##### ` classnotirepl = 3 `<br>
Command Description | Input Type | Accepted Parameters
--- | --- | ---
Minimum user class to notify about      | int | 0, 1, 2, 3, 4, 5, 10 or 11<br>
<br>
##### ` classnotikick = 3 `<br>
Command Description | Input Type | Accepted Parameters
--- | --- | ---
Minimum user class to notify about      | int | 0, 1, 2, 3, 4, 5, 10 or 11<br>
<br>
##### ` classnotiban = 3 `<br>
Command Description | Input Type | Accepted Parameters
--- | --- | ---
Minimum user class to notify about      | int | 0, 1, 2, 3, 4, 5, 10 or 11<br>
<br>
##### ` classnotireg = 3 `<br>
Command Description | Input Type | Accepted Parameters
--- | --- | ---
Minimum user class to notify about      | int | 0, 1, 2, 3, 4, 5, 10 or 11<br>
<br>
##### ` classnoticonfig = 5 `<br>
Command Description | Input Type | Accepted Parameters
--- | --- | ---
Minimum user class to notify about      | int | 0, 1, 2, 3, 4, 5, 10 or 11<br>
<br>
##### ` classnotiredir = 5 `<br>
Command Description | Input Type | Accepted Parameters
--- | --- | ---
Minimum user class to notify about      | int | 0, 1, 2, 3, 4, 5, 10 or 11<br>
<br>
##### ` classnotibadctm = 11 `<br>
Command Description | Input Type | Accepted Parameters
--- | --- | ---
Minimum user class to notify about      | int | 0, 1, 2, 3, 4, 5, 10 or 11<br>
<br>
##### ` classnotiunk = 3 `<br>
Command Description | Input Type | Accepted Parameters
--- | --- | ---
Minimum user class to notify about      | int | 0, 1, 2, 3, 4, 5, 10 or 11<br>
<br>
##### ` classnotioff = 3 `<br>
Command Description | Input Type | Accepted Parameters
--- | --- | ---
Minimum user class to notify about      | int | 0, 1, 2, 3, 4, 5, 10 or 11<br>
<br>
##### ` classnotiledoact = 5 `<br>
Command Description | Input Type | Accepted Parameters
--- | --- | ---
Minimum user class to notify about      | int | 0, 1, 2, 3, 4, 5, 10 or 11<br>
<br>
##### ` classnotiprotoflood = 3 `<br>
Command Description | Input Type | Accepted Parameters
--- | --- | ---
Minimum user class to notify about      | int | 0, 1, 2, 3, 4, 5, 10 or 11<br>
<br>
##### ` classnotiauth = 3 `<br>
Command Description | Input Type | Accepted Parameters
--- | --- | ---
Minimum user class to notify about      | int | 0, 1, 2, 3, 4, 5, 10 or 11<br>
<br>
##### ` classnotiwelcome = 3 `<br>
Command Description | Input Type | Accepted Parameters
--- | --- | ---
Minimum user class to notify about      | int | 0, 1, 2, 3, 4, 5, 10 or 11<br>
<br>
##### ` classnotibotpm = 3 `<br>
Command Description | Input Type | Accepted Parameters
--- | --- | ---
Minimum user class to notify about      | int | 0, 1, 2, 3, 4, 5, 10 or 11<br>
<br>
##### ` classnotihardban = 3 `<br>
Command Description | Input Type | Accepted Parameters
--- | --- | ---
Minimum user class to notify about      | int | 0, 1, 2, 3, 4, 5, 10 or 11<br>
<br>
##### ` classnotiipwatch = 10 `<br>
Command Description | Input Type | Accepted Parameters
--- | --- | ---
Minimum user class to notify about      | int | 0, 1, 2, 3, 4, 5, 10 or 11<br>
<br>
##### ` classnotiblist = 3 `<br>
Command Description | Input Type | Accepted Parameters
--- | --- | ---
Minimum user class to notify about      | int | 0, 1, 2, 3, 4, 5, 10 or 11<br>
<br>
##### ` classnoticust = 0 `<br>
Command Description | Input Type | Accepted Parameters
--- | --- | ---
Minimum user class to notify about      | int | 0, 1, 2, 3, 4, 5, 10 or 11<br>
<br>
##### ` classnotipeakuc = 0 `<br>
Command Description | Input Type | Accepted Parameters
--- | --- | ---
Minimum user class to notify about      | int | 0, 1, 2, 3, 4, 5, 10 or 11<br>
<br>
##### ` classnotipeakts = 0 `<br>
Command Description | Input Type | Accepted Parameters
--- | --- | ---
Minimum user class to notify about      | int | 0, 1, 2, 3, 4, 5, 10 or 11<br>
<br>
<br>
<br>
##### ` micheck = 1 `<br>
Command Description | Input Type | Accepted Parameters
--- | --- | ---
Forbidden MyInfo check is globally enabled | int | 0 or 1<br>
<br>
##### ` micallall = 0 `<br>
Command Description | Input Type | Accepted Parameters
--- | --- | ---
Make MyInfo check much more intensive | int | 0 or 1<br>
<br>
##### ` michnick = 1 `<br>
Command Description | Input Type | Accepted Parameters
--- | --- | ---
Forbidden          check is enabled | int | 0 or 1<br>
<br>
##### ` michdesc = 0 `<br>
Command Description | Input Type | Accepted Parameters
--- | --- | ---
Forbidden          check is enabled | int | 0 or 1<br>
<br>
##### ` michtag = 1 `<br>
Command Description | Input Type | Accepted Parameters
--- | --- | ---
Forbidden          check is enabled | int | 0 or 1<br>
<br>
##### ` michconn = 0 `<br>
Command Description | Input Type | Accepted Parameters
--- | --- | ---
Forbidden          check is enabled | int | 0 or 1<br>
<br>
##### ` michemail = 1 `<br>
Command Description | Input Type | Accepted Parameters
--- | --- | ---
Forbidden          check is enabled | int | 0 or 1<br>
<br>
##### ` michshare = 0 `<br>
Command Description | Input Type | Accepted Parameters
--- | --- | ---
Forbidden          check is enabled | int | 0 or 1<br>
<br>
##### ` michip = 0 `<br>
Command Description | Input Type | Accepted Parameters
--- | --- | ---
Forbidden          check is enabled | int | 0 or 1<br>
<br>
##### ` michcc = 0 `<br>
Command Description | Input Type | Accepted Parameters
--- | --- | ---
Forbidden          check is enabled | int | 0 or 1<br>
<br>
##### ` michdns = 0 `<br>
Command Description | Input Type | Accepted Parameters
--- | --- | ---
Forbidden          check is enabled | int | 0 or 1<br>
<br>
##### ` michsup = 0 `<br>
Command Description | Input Type | Accepted Parameters
--- | --- | ---
Forbidden          check is enabled | int | 0 or 1<br>
<br>
##### ` michver = 0 `<br>
Command Description | Input Type | Accepted Parameters
--- | --- | ---
Forbidden          check is enabled | int | 0 or 1<br>
<br>
##### ` michfakenum = 0 `<br>
Command Description | Input Type | Accepted Parameters
--- | --- | ---
Forbidden          check is enabled | int | 0 or 1<br>
<br>
##### ` michfakediv = 0 `<br>
Command Description | Input Type | Accepted Parameters
--- | --- | ---
Forbidden          check is enabled | int | 0 or 1<br>
<br>
##### ` michclone = 1 `<br>
Command Description | Input Type | Accepted Parameters
--- | --- | ---
Forbidden          check is enabled | int | 0 or 1<br>
<br>
##### ` michsameip = 1 `<br>
Command Description | Input Type | Accepted Parameters
--- | --- | ---
Forbidden          check is enabled | int | 0 or 1<br>
<br>
##### ` minickmessage = Forbidden nick detected: * `<br>
Command Description | Input Type | Accepted Parameters
--- | --- | ---
<br>
<br>
##### ` midescmessage = Forbidden description detected: * `<br>
Command Description | Input Type | Accepted Parameters
--- | --- | ---
Reason on forbidden           kick | int | "text"<br>
<br>
##### ` mitagmessage = Forbidden tag detected: * `<br>
Command Description | Input Type | Accepted Parameters
--- | --- | ---
Reason on forbidden           kick | int | "text"<br>
<br>
##### ` miconnmessage = Forbidden connection type detected: * `<br>
Command Description | Input Type | Accepted Parameters
--- | --- | ---
Reason on forbidden           kick | int | "text"<br>
<br>
##### ` miemailmessage = Forbidden email detected: * `<br>
Command Description | Input Type | Accepted Parameters
--- | --- | ---
Reason on forbidden           kick | int | "text"<br>
<br>
##### ` misharemessage = Forbidden share size detected: * `<br>
Command Description | Input Type | Accepted Parameters
--- | --- | ---
Reason on forbidden           kick | int | "text"<br>
<br>
##### ` miipmessage = Forbidden IP address detected: * `<br>
Command Description | Input Type | Accepted Parameters
--- | --- | ---
Reason on forbidden           kick | int | "text"<br>
<br>
##### ` miccmessage = Forbidden country code detected: * `<br>
Command Description | Input Type | Accepted Parameters
--- | --- | ---
Reason on forbidden           kick | int | "text"<br>
<br>
##### ` midnsmessage = Forbidden DNS detected: * `<br>
Command Description | Input Type | Accepted Parameters
--- | --- | ---
Reason on forbidden           kick | int | "text"<br>
<br>
##### ` misupmessage = Forbidden client supports detected: * `<br>
Command Description | Input Type | Accepted Parameters
--- | --- | ---
Reason on forbidden           kick | int | "text"<br>
<br>
##### ` mivermessage = Forbidden NMDC version detected: * `<br>
Command Description | Input Type | Accepted Parameters
--- | --- | ---
Reason on forbidden           kick | int | "text"<br>
<br>
##### ` mifakemessage = Fake share detected: * `<br>
Command Description | Input Type | Accepted Parameters
--- | --- | ---
Reason on forbidden           kick | int | "text"<br>
<br>
##### ` miclonemessage = Clone of yourself detected: * `<br>
Command Description | Input Type | Accepted Parameters
--- | --- | ---
Reason on forbidden           kick | int | "text"<br>
<br>
##### ` misameipmessage = Connection from same IP detected: * `<br>
Command Description | Input Type | Accepted Parameters
--- | --- | ---
Reason on forbidden           kick | int | "text"<br>
<br>
##### ` mitbantime = 3h `<br>
Command Description | Input Type | Accepted Parameters
--- | --- | ---
Temporary ban time on bad MyInfo occurrence | int | #s, #m, #h, #d, #w #M or #y where # represents a number<br>
<br>
##### ` miclonekicktime = 30m `<br>
Command Description | Input Type | Accepted Parameters
--- | --- | ---
<br>
<br>
<br>
<br>
##### ` kickunkusers = 0 `<br>
Command Description | Input Type | Accepted Parameters
--- | --- | ---
Kick users who send unknown garbage protocol commands | int | 0 or 1<br>
<br>
##### ` unkbeforelogin = 0 `<br>
Command Description | Input Type | Accepted Parameters
--- | --- | ---
<br>
<br>
##### ` unktbantime = 3h `<br>
Command Description | Input Type | Accepted Parameters
--- | --- | ---
Temporary ban time for users who send unknown garbage protocol commands | int | #s, #m, #h, #d, #w #M or #y where # represents a number<br>
<br>
##### ` unkkickreason = Unknown protocol command detected from your client: * `<br>
Command Description | Input Type | Accepted Parameters
--- | --- | ---
Reason on unknown protocol command kick | int | "text"<br>
<br>
<br>
<br>
##### ` authrunning = 0 `<br>
Command Description | Input Type | Accepted Parameters
--- | --- | ---
IP authorization is enabled | int | 0 or 1<br>
<br>
##### ` authmessage = Your IP doesn't match the authorization IP set for your nick. `<br>
Command Description | Input Type | Accepted Parameters
--- | --- | ---
Message on unauthorized connection | int | Text<br>
<br>
<br>
<br>
##### ` regnewpubenable = 1 `<br>
Command Description | Input Type | Accepted Parameters
--- | --- | ---
<br>
<br>
##### ` regnewpubmsgreg = Welcome our New Member: <nick> `<br>
Command Description | Input Type | Accepted Parameters
--- | --- | ---
<br>
<br>
##### ` regnewpubmsgvip =  Welcome our New Member: <nick>`<br>
Command Description | Input Type | Accepted Parameters
--- | --- | ---
<br>
<br>
##### ` regnewpubmsgop =  Welcome our New Member: <nick>`<br>
Command Description | Input Type | Accepted Parameters
--- | --- | ---
<br>
<br>
##### ` regnewpubmsgcheef =  Welcome our New Member: <nick>`<br>
Command Description | Input Type | Accepted Parameters
--- | --- | ---
<br>
<br>
##### ` regnewpubmsgadmin =  Welcome our New Member: <nick>`<br>
Command Description | Input Type | Accepted Parameters
--- | --- | ---
<br>
<br>
##### ` regnewpubmsgmaster =  Welcome our New Member: <nick>`<br>
Command Description | Input Type | Accepted Parameters
--- | --- | ---
<br>
<br>
<br>
<br>
##### ` regkickaction = 1 `<br>
Command Description | Input Type | Accepted Parameters
--- | --- | ---
Action on kick of registered user | int | 0, 1 or 2<br>
<br>
##### ` regmechatcnt = 0 `<br>
Command Description | Input Type | Accepted Parameters
--- | --- | ---
<br>
<br>
##### ` regmeuptime = 0.5 `<br>
Command Description | Input Type | Accepted Parameters
--- | --- | ---
<br>
<br>
##### ` searchuptime = 0 `<br>
Command Description | Input Type | Accepted Parameters
--- | --- | ---
<br>
<br>
##### ` searuptimeact = 0 `<br>
Command Description | Input Type | Accepted Parameters
--- | --- | ---
<br>
<br>
##### ` showuseruptime = 1 `<br>
Command Description | Input Type | Accepted Parameters
--- | --- | ---
<br>
<br>
<br>
<br>
##### ` custnickclass = 3 `<br>
Command Description | Input Type | Accepted Parameters
--- | --- | ---
Minimum class that is allowed to use custom nicks | int | 0, 1, 2, 3, 4, 5, 10 or 11<br>
<br>
##### ` custlistclass = 0 `<br>
Command Description | Input Type | Accepted Parameters
--- | --- | ---
Minimum class that is allowed to use custom nicks | int | 0, 1, 2, 3, 4, 5, 10 or 11<br>
<br>
##### ` custmaxlen = 64 `<br>
Command Description | Input Type | Accepted Parameters
--- | --- | ---
Maximum length for a custom nick | int | 3 to 64<br>
<br>
##### ` savecustnicks = 1 `<br>
Command Description | Input Type | Accepted Parameters
--- | --- | ---
Save custom nicks when user logs out, hub is restarted, script is unloaded, or the feature is disabled | int | 0 or 1<br>
<br>
<br>
<br>
##### ` opkeyclass = 11 `<br>
Command Description | Input Type | Accepted Parameters
--- | --- | ---
<br>
<br>
##### ` opkeyshare = 0 `<br>
Command Description | Input Type | Accepted Parameters
--- | --- | ---
<br>
<br>
##### ` opkeyself = 11 `<br>
Command Description | Input Type | Accepted Parameters
--- | --- | ---
<br>
<br>
<br>
<br>
##### ` enablevipkick = 0 `<br>
Command Description | Input Type | Accepted Parameters
--- | --- | ---
<br>
<br>
##### ` votekickclass = 11 `<br>
Command Description | Input Type | Accepted Parameters
--- | --- | ---
<br>
<br>
##### ` votekickcount = 5 `<br>
Command Description | Input Type | Accepted Parameters
--- | --- | ---
<br>
<br>
<br>
<br>
##### ` reluseclass = 0 `<br>
Command Description | Input Type | Accepted Parameters
--- | --- | ---
Minimum class that is allowed to use release list | int | 0, 1, 2, 3, 4, 5, 10 or 11<br>
<br>
##### ` relmodclass = 3 `<br>
Command Description | Input Type | Accepted Parameters
--- | --- | ---
<br>
<br>
##### ` welcomeclass = 3 `<br>
Command Description | Input Type | Accepted Parameters
--- | --- | ---
Minimum class that is allowed to use welcome messages | int | 0, 1, 2, 3, 4, 5, 10 or 11<br>
<br>
##### ` offmsgclass = 3 `<br>
Command Description | Input Type | Accepted Parameters
--- | --- | ---
Minimum class that is allowed to use offline messenger | int | 0, 1, 2, 3, 4, 5, 10 or 11<br>
<br>
##### ` mchistclass = 0 `<br>
Command Description | Input Type | Accepted Parameters
--- | --- | ---
<br>
<br>
##### ` chatmodeclass = 3 `<br>
Command Description | Input Type | Accepted Parameters
--- | --- | ---
<br>
<br>
##### ` sayclass = 3 `<br>
Command Description | Input Type | Accepted Parameters
--- | --- | ---
Minimum operator class that is allowed to use say command | int | 3, 4, 5, 10 or 11<br>
<br>
##### ` clearclass = 3 `<br>
Command Description | Input Type | Accepted Parameters
--- | --- | ---
<br>
<br>
<br>
<br>
##### ` chatrunning = 1 `<br>
Command Description | Input Type | Accepted Parameters
--- | --- | ---
Chatroom feature is enabled | int | 0 or 1<br>
<br>
##### ` ccroomrunning = 0 `<br>
Command Description | Input Type | Accepted Parameters
--- | --- | ---
<br>
<br>
##### ` ccroomstyle = # <cc> `<br>
Command Description | Input Type | Accepted Parameters
--- | --- | ---
<br>
<br>
##### ` ccroomautocls = 3 `<br>
Command Description | Input Type | Accepted Parameters
--- | --- | ---
<br>
<br>
##### ` ccroommancls = 3 `<br>
Command Description | Input Type | Accepted Parameters
--- | --- | ---
<br>
<br>
##### ` roomusernotify = 1 `<br>
Command Description | Input Type | Accepted Parameters
--- | --- | ---
<br>
<br>
##### ` chathistlimit = 300 `<br>
Command Description | Input Type | Accepted Parameters
--- | --- | ---
<br>
<br>
##### ` chathistbotmsg = 1 `<br>
Command Description | Input Type | Accepted Parameters
--- | --- | ---
<br>
<br>
##### ` chathistipclass = 11 `<br>
Command Description | Input Type | Accepted Parameters
--- | --- | ---
<br>
<br>
<br>
<br>
##### ` remrunning = 1 `<br>
Command Description | Input Type | Accepted Parameters
--- | --- | ---
Reminder feature is enabled | int | 0 or 1<br>
<br>
##### ` trigrunning = 0 `<br>
Command Description | Input Type | Accepted Parameters
--- | --- | ---
Trigger feature is enabled | int | 0 or 1<br>
<br>
##### ` replrunning = 1 `<br>
Command Description | Input Type | Accepted Parameters
--- | --- | ---
Replace feature is enabled | int | 0 or 1<br>
<br>
##### ` replprotect = 0 `<br>
Command Description | Input Type | Accepted Parameters
--- | --- | ---
<br>
<br>
##### ` resprunning = 1 `<br>
Command Description | Input Type | Accepted Parameters
--- | --- | ---
Chat Responder feature is enabled | int | 0 or 1<br>
<br>
##### ` respdelay = 1 `<br>
Command Description | Input Type | Accepted Parameters
--- | --- | ---
<br>
<br>
<br>
<br>
##### ` newsclass = 0 `<br>
Command Description | Input Type | Accepted Parameters
--- | --- | ---
Minimum class to use hub news | int | 0, 1, 2, 3, 4, 5, 10 or 11<br>
<br>
##### ` newsautolines = 0 `<br>
Command Description | Input Type | Accepted Parameters
--- | --- | ---
<br>
<br>
<br>
<br>
##### ` chatrankclass = 1 `<br>
Command Description | Input Type | Accepted Parameters
--- | --- | ---
Minimum class to use chat ranks | int | 0, 1, 2, 3, 4, 5, 10 or 11<br>
<br>
##### ` sharerankclass = 1 `<br>
Command Description | Input Type | Accepted Parameters
--- | --- | ---
Minimum class to use share ranks | int | 0, 1, 2, 3, 4, 5, 10 or 11<br>
<br>
##### ` shareranmin = 500 `<br>
Command Description | Input Type | Accepted Parameters
--- | --- | ---
Minimum share in GiB to use share ranks | int | 1 to 1024<br>
<br>
##### ` oprankclass = 3 `<br>
Command Description | Input Type | Accepted Parameters
--- | --- | ---
Minimum class to use operator ranks | int | 0, 1, 2, 3, 4, 5, 10 or 11<br>
<br>
##### ` searrankclass = 3 `<br>
Command Description | Input Type | Accepted Parameters
--- | --- | ---
<br>
<br>
##### ` wordrankclass = 3 `<br>
Command Description | Input Type | Accepted Parameters
--- | --- | ---
Minimum class to use word ranks | int | 0, 1, 2, 3, 4, 5, 10 or 11<br>
<br>
##### ` wordranmin = 5 `<br>
Command Description | Input Type | Accepted Parameters
--- | --- | ---
Minimum length of a word to use in word ranks | int | 1 to 25<br>
<br>
##### ` wordranmax = 25 `<br>
Command Description | Input Type | Accepted Parameters
--- | --- | ---
Maximum length of a word to use in word ranks | int | 1 to 100<br>
<br>
##### ` ranklimit = 25 `<br>
Command Description | Input Type | Accepted Parameters
--- | --- | ---
Limit for rank lists | int | 1 to 999<br>
<br>
##### ` ccstatsclass = 0 `<br>
Command Description | Input Type | Accepted Parameters
--- | --- | ---
<br>
<br>
##### ` savecchistory = 0 `<br>
Command Description | Input Type | Accepted Parameters
--- | --- | ---
<br>
<br>
<br>
<br>
##### ` histlimit = 500 `<br>
Command Description | Input Type | Accepted Parameters
--- | --- | ---
Maximum number of messages that can be stored for chat history | int | 0 to 999<br>
<br>
##### ` histbotmsg = 1 `<br>
Command Description | Input Type | Accepted Parameters
--- | --- | ---
Log messages written from bot | int | 0 or 1<br>
<br>
##### ` histautolines = 15 `<br>
Command Description | Input Type | Accepted Parameters
--- | --- | ---
Number of MC lines to automatically send on connect | int | 0 to 100<br>
<br>
##### ` ophistautolines = 0 `<br>
Command Description | Input Type | Accepted Parameters
--- | --- | ---
<br>
<br>
##### ` histautolinemax = 256 `<br>
Command Description | Input Type | Accepted Parameters
--- | --- | ---
<br>
<br>
##### ` histautonewlinedel = 1 `<br>
Command Description | Input Type | Accepted Parameters
--- | --- | ---
<br>
<br>
##### ` histshowipclass = 5 `<br>
Command Description | Input Type | Accepted Parameters
--- | --- | ---
<br>
<br>
<br>
<br>
##### ` autoupdcheck = 24 `<br>
Command Description | Input Type | Accepted Parameters
--- | --- | ---
<br>
<br>
##### ` addspecialver = 0 `<br>
Command Description | Input Type | Accepted Parameters
--- | --- | ---
<br>
<br>
##### ` addledobot = 0 `<br>
Command Description | Input Type | Accepted Parameters
--- | --- | ---
Add Ledokol bot to user list | int | 0 or 1<br>
<br>
##### ` ledobotnick = # Ledokol `<br>
Command Description | Input Type | Accepted Parameters
--- | --- | ---
Nick of Ledokol bot | int | Text<br>
<br>
##### ` ledobotmail =  `<br>
Command Description | Input Type | Accepted Parameters
--- | --- | ---
Ledokol bot Email:: Text<br>
<br>
##### ` ledobotsize = -1 `<br>
Command Description | Input Type | Accepted Parameters
--- | --- | ---
Ledokol bot Share Size:: Text<br>
<br>
<br>
<br>
##### ` useextrafeed = 0 `<br>
Command Description | Input Type | Accepted Parameters
--- | --- | ---
Use another feed room instead of Ledokol bot or operators chat | int | 0 or 1<br>
<br>
##### ` extrafeednick = # Feed `<br>
Command Description | Input Type | Accepted Parameters
--- | --- | ---
The nick of another feed room | int | Text<br>
<br>
<br>
<br>
##### ` timebotint = 0 `<br>
Command Description | Input Type | Accepted Parameters
--- | --- | ---
Time interval in seconds | int | 0 to 86400<br>
<br>
##### ` timebotnick = # %d/%m %H:%M `<br>
Command Description | Input Type | Accepted Parameters
--- | --- | ---
Defines how time bot nick will look | int | <br>
<br>
##### ` fasttimebot = 0 `<br>
Command Description | Input Type | Accepted Parameters
--- | --- | ---
<br>
<br>
<br>
<br>
##### ` srvtimediff = 0 `<br>
Command Description | Input Type | Accepted Parameters
--- | --- | ---
Server time zone difference in seconds | int | -43200 to 43200<br>
<br>
##### ` longdateformat = %Y-%m-%d `<br>
Command Description | Input Type | Accepted Parameters
--- | --- | ---
<br>
<br>
##### ` dateformat = %d/%m `<br>
Command Description | Input Type | Accepted Parameters
--- | --- | ---
Date format to use all over the script ::<br>
<br>
##### ` timeformat = %H:%M `<br>
Command Description | Input Type | Accepted Parameters
--- | --- | ---
Time format to use all over the script ::<br>
<br>
##### ` shrtuptimefmt = %s:%s:%s:%s:%s `<br>
Command Description | Input Type | Accepted Parameters
--- | --- | ---
<br>
<br>
<br>
<br>
##### ` statscollint = 0 `<br>
Command Description | Input Type | Accepted Parameters
--- | --- | ---
<br>
<br>
##### ` userrecmsg = New user record since <shortdate>: <old> -> <new> `<br>
Command Description | Input Type | Accepted Parameters
--- | --- | ---
<br>
<br>
##### ` sharerecmsg = New share record since <shortdate>: <old> -> <new> `<br>
Command Description | Input Type | Accepted Parameters
--- | --- | ---
<br>
<br>
<br>
<br>
##### ` rolltopicint = 0 `<br>
Command Description | Input Type | Accepted Parameters
--- | --- | ---
<br>
<br>
##### ` rolltopicspace = 5 `<br>
Command Description | Input Type | Accepted Parameters
--- | --- | ---
<br>
<br>
##### ` showtopicowner = 1 `<br>
Command Description | Input Type | Accepted Parameters
--- | --- | ---
<br>
<br>
<br>
<br>
##### ` chatantiflood = 1 `<br>
Command Description | Input Type | Accepted Parameters
--- | --- | ---
<br>
<br>
##### ` chatfloodallcount = 15 `<br>
Command Description | Input Type | Accepted Parameters
--- | --- | ---
<br>
<br>
##### ` chatfloodallint = 10 `<br>
Command Description | Input Type | Accepted Parameters
--- | --- | ---
<br>
<br>
##### ` chatfloodonecount = 10 `<br>
Command Description | Input Type | Accepted Parameters
--- | --- | ---
<br>
<br>
##### ` chatfloodoneint = 120 `<br>
Command Description | Input Type | Accepted Parameters
--- | --- | ---
<br>
<br>
##### ` chatfloodcount = 10 `<br>
Command Description | Input Type | Accepted Parameters
--- | --- | ---
<br>
<br>
##### ` chatfloodint = 5 `<br>
Command Description | Input Type | Accepted Parameters
--- | --- | ---
<br>
<br>
##### ` chatfloodaction = 0 `<br>
Command Description | Input Type | Accepted Parameters
--- | --- | ---
<br>
<br>
##### ` chatfloodcmdgag = 0 `<br>
Command Description | Input Type | Accepted Parameters
--- | --- | ---
<br>
<br>
##### ` ipconantiflint = 0 `<br>
Command Description | Input Type | Accepted Parameters
--- | --- | ---
<br>
<br>
##### ` enablehardban = 0 `<br>
Command Description | Input Type | Accepted Parameters
--- | --- | ---
<br>
<br>
##### ` useblacklist = 0 `<br>
Command Description | Input Type | Accepted Parameters
--- | --- | ---
<br>
<br>
<br>
<br>
##### ` protofloodctmcnt = 0 `<br>
Command Description | Input Type | Accepted Parameters
--- | --- | ---
<br>
<br>
##### ` protofloodctmint = 10 `<br>
Command Description | Input Type | Accepted Parameters
--- | --- | ---
<br>
<br>
##### ` protofloodctmact = 0 `<br>
Command Description | Input Type | Accepted Parameters
--- | --- | ---
<br>
<br>
<br>
<br>
##### ` enableuserlog = 1 `<br>
Command Description | Input Type | Accepted Parameters
--- | --- | ---
<br>
<br>
##### ` ulogautoclean = 30 `<br>
Command Description | Input Type | Accepted Parameters
--- | --- | ---
<br>
<br>
##### ` logallmyinfos = 1 `<br>
Command Description | Input Type | Accepted Parameters
--- | --- | ---
<br>
<br>
##### ` enableipwatch = 1 `<br>
Command Description | Input Type | Accepted Parameters
--- | --- | ---
<br>
<br>
<br>
<br>
##### ` chatcodeon = 0 `<br>
Command Description | Input Type | Accepted Parameters
--- | --- | ---
<br>
<br>
##### ` chatcodeflag = 0 `<br>
Command Description | Input Type | Accepted Parameters
--- | --- | ---
<br>
<br>
##### ` codemaxclass = 2 `<br>
Command Description | Input Type | Accepted Parameters
--- | --- | ---
<br>
<br>
##### ` codelength = 4 `<br>
Command Description | Input Type | Accepted Parameters
--- | --- | ---
<br>
<br>
##### ` codecharlist = AaBbCcDdEeFfGgHhIiJjKkLlMmNnOoPpQqRrSsTtUuVvWwXxYyZz123456789 `<br>
Command Description | Input Type | Accepted Parameters
--- | --- | ---
<br>
<br>
##### ` codecharsep =  `<br>
Command Description | Input Type | Accepted Parameters
--- | --- | ---
<br>
<br>
##### ` codetext = Please specify chat security code: <code> `<br>
Command Description | Input Type | Accepted Parameters
--- | --- | ---
<br>
<br>
##### ` pmminclass = 0 `<br>
Command Description | Input Type | Accepted Parameters
--- | --- | ---
<br>
<br>
<br>
<br>
##### ` ctmminclass = 1 `<br>
Command Description | Input Type | Accepted Parameters
--- | --- | ---
<br>
<br>
##### ` ctmmsginterval = 300 `<br>
Command Description | Input Type | Accepted Parameters
--- | --- | ---
<br>
<br>
##### ` ctmblockmsg = You aren't allowed to connect to other users. `<br>
Command Description | Input Type | Accepted Parameters
--- | --- | ---
<br>
<br>
<br>
<br>
##### ` instusermenu = 0 `<br>
Command Description | Input Type | Accepted Parameters
--- | --- | ---
<br>
<br>
##### ` instrcmenu = 0 `<br>
Command Description | Input Type | Accepted Parameters
--- | --- | ---
<br>
<br>
##### ` usermenuname = .:: Ledokol menu `<br>
Command Description | Input Type | Accepted Parameters
--- | --- | ---
<br>
<br>
##### ` enablecmdlog = 1 `<br>
Command Description | Input Type | Accepted Parameters
--- | --- | ---
<br>
<br>
<br>
<br>
##### ` funrandomchat = 0 `<br>
Command Description | Input Type | Accepted Parameters
--- | --- | ---
Fun random nick chat is enabled | int | 0 or 1 <br>
<br>
##### ` useripsupport = 1 `<br>
Command Description | Input Type | Accepted Parameters
--- | --- | ---
<br>
<br>
##### ` useripinchat = 0 `<br>
Command Description | Input Type | Accepted Parameters
--- | --- | ---
Show user IP in chat | int | 0 or 1 <br>
<br>
##### ` tolowcharcase = 0 `<br>
Command Description | Input Type | Accepted Parameters
--- | --- | ---
<br>
<br>
##### ` translitmode = 0 `<br>
Command Description | Input Type | Accepted Parameters
--- | --- | ---
<br>
<br>
##### ` langfileprefix =  `<br>
Command Description | Input Type | Accepted Parameters
--- | --- | ---
Prefix for translation file | int | <br>
<br>
<br>
<br>
