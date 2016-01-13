# Ledokol Configuration
` mincommandclass = 3 `<br>

Value | InputType | Description
------ | ------ | ------
Minimum operator class that can use Ledokol operator commands |  | 3, 4, 5 or 10<br>

` minusrcommandclass = 0 `<br>

Value | InputType | Description
------ | ------ | ------
Minimum user class that can use Ledokol user commands |  | 0, 1, 2, 3, 4, 5 or 10<br>

` commandstopm = 1 `<br>

Value | InputType | Description
------ | ------ | ------
Ledokol command output destination is PM |  | 0 or 1<br>


` scanbelowclass = 2 `<br>

Value | InputType | Description
------ | ------ | ------
Class below this will be scanned for different actions that are enabled |  | 1, 2, 3, 4, 5 or 10<br>

` thirdacttime = 1d `<br>

Value | InputType | Description
------ | ------ | ------
Temporary ban time for 3rd action |  | #s, #m, #h, #d, #w #M or #y where # represents a number<br>

` seventhacttime =  `<br>

Value | InputType | Description
------ | ------ | ------
Temporary ban time for 7th action |  | #s, #m, #h, #d, #w #M or #y where # represents a number<br>

` sixthactaddr = someothergreat.hub:411 `<br>

Value | InputType | Description
------ | ------ | ------
Redirect address for 6th action |  | Hub address<br>

` ninthactrepmsg = Sorry. I won't be spamming this hub again. `<br>

Value | InputType | Description
------ | ------ | ------

` enableantispam = 1 `<br>

Value | InputType | Description
------ | ------ | ------
Antispam is enabled |  | 0 or 1<br>

` antispamdebug = 0 `<br>

Value | InputType | Description
------ | ------ | ------
Antispam is DeBug enabled |  | 0 or 1<br>

` antibelowclass = 2 `<br>

Value | InputType | Description
------ | ------ | ------

` allowspamtoops = 0 `<br>

Value | InputType | Description
------ | ------ | ------

` checkcmdspam = 1 `<br>

Value | InputType | Description
------ | ------ | ------

` antikreason = Spam detected: * `<br>

Value | InputType | Description
------ | ------ | ------
Reason that is used on antispam kick and temporary ban action |  |"text"<br>

` antimessage = Your message wasn't sent due to spam detection. Please contact the hub administration if you disagree with this decision. `<br>

Value | InputType | Description
------ | ------ | ------
Message that appears to user on spam occurrence |  | Text<br>


` enablesearfilt = 1 `<br>

Value | InputType | Description
------ | ------ | ------
Search filter is enabled |  | 0 or 1<br>

` sefireason = Forbidden search request detected: * `<br>

Value | InputType | Description
------ | ------ | ------
Reason that is used on search filter kick and temporary ban
action<br>

` searfiltmsg = Your search request is forbidden and therefore discarded: * `<br>

Value | InputType | Description
------ | ------ | ------
Message that appears on filtered search<br>


` avsearchint = 30 `<br>

Value | InputType | Description
------ | ------ | ------

` avfilediff = 256 `<br>

Value | InputType | Description
------ | ------ | ------

` avfilecount = 30 `<br>

Value | InputType | Description
------ | ------ | ------

` avuserfree = 180 `<br>

Value | InputType | Description
------ | ------ | ------

` avfeedverb = 2 `<br>

Value | InputType | Description
------ | ------ | ------

` avsendtodb = 1 `<br>

Value | InputType | Description
------ | ------ | ------

` avdbloadint = 30 `<br>

Value | InputType | Description
------ | ------ | ------

` avrandrequest = 1 `<br>

Value | InputType | Description
------ | ------ | ------

` avsearservaddr =  `<br>

Value | InputType | Description
------ | ------ | ------

` avsearservport = 4112 `<br>

Value | InputType | Description
------ | ------ | ------

` avdetaction = 1 `<br>

Value | InputType | Description
------ | ------ | ------

` avkicktext = Virus spreaders are not welcome here _ban_30d `<br>

Value | InputType | Description
------ | ------ | ------


` classnotianti = 3 `<br>

Value | InputType | Description
------ | ------ | ------
Minimum user class to notify about antispam occurrences and actions |  | 0, 1, 2, 3, 4, 5, 10 or 11<br>

` classnotiex = 3 `<br>

Value | InputType | Description
------ | ------ | ------
Minimum user class to notify about      |  | 0, 1, 2, 3, 4, 5, 10 or 11<br>

` classnotisefi = 3 `<br>

Value | InputType | Description
------ | ------ | ------
Minimum user class to notify about      |  | 0, 1, 2, 3, 4, 5, 10 or 11<br>

` classnotiav = 3 `<br>

Value | InputType | Description
------ | ------ | ------
Minimum user class to notify about      |  | 0, 1, 2, 3, 4, 5, 10 or 11<br>

` classnotimich = 3 `<br>

Value | InputType | Description
------ | ------ | ------
Minimum user class to notify about      |  | 0, 1, 2, 3, 4, 5, 10 or 11<br>

` classnotiflood = 3 `<br>

Value | InputType | Description
------ | ------ | ------
Minimum user class to notify about      |  | 0, 1, 2, 3, 4, 5, 10 or 11<br>

` classnotigagip = 3 `<br>

Value | InputType | Description
------ | ------ | ------
Minimum user class to notify about      |  | 0, 1, 2, 3, 4, 5, 10 or 11<br>

` classnoticom = 5 `<br>

Value | InputType | Description
------ | ------ | ------
Minimum user class to notify about      |  | 0, 1, 2, 3, 4, 5, 10 or 11<br>

` classnotisay = 3 `<br>

Value | InputType | Description
------ | ------ | ------
Minimum user class to notify about      |  | 0, 1, 2, 3, 4, 5, 10 or 11<br>

` classnotirepl = 3 `<br>

Value | InputType | Description
------ | ------ | ------
Minimum user class to notify about      |  | 0, 1, 2, 3, 4, 5, 10 or 11<br>

` classnotikick = 3 `<br>

Value | InputType | Description
------ | ------ | ------
Minimum user class to notify about      |  | 0, 1, 2, 3, 4, 5, 10 or 11<br>

` classnotiban = 3 `<br>

Value | InputType | Description
------ | ------ | ------
Minimum user class to notify about      |  | 0, 1, 2, 3, 4, 5, 10 or 11<br>

` classnotireg = 3 `<br>

Value | InputType | Description
------ | ------ | ------
Minimum user class to notify about      |  | 0, 1, 2, 3, 4, 5, 10 or 11<br>

` classnoticonfig = 5 `<br>

Value | InputType | Description
------ | ------ | ------
Minimum user class to notify about      |  | 0, 1, 2, 3, 4, 5, 10 or 11<br>

` classnotiredir = 5 `<br>

Value | InputType | Description
------ | ------ | ------
Minimum user class to notify about      |  | 0, 1, 2, 3, 4, 5, 10 or 11<br>

` classnotibadctm = 11 `<br>

Value | InputType | Description
------ | ------ | ------
Minimum user class to notify about      |  | 0, 1, 2, 3, 4, 5, 10 or 11<br>

` classnotiunk = 3 `<br>

Value | InputType | Description
------ | ------ | ------
Minimum user class to notify about      |  | 0, 1, 2, 3, 4, 5, 10 or 11<br>

` classnotioff = 3 `<br>

Value | InputType | Description
------ | ------ | ------
Minimum user class to notify about      |  | 0, 1, 2, 3, 4, 5, 10 or 11<br>

` classnotiledoact = 5 `<br>

Value | InputType | Description
------ | ------ | ------
Minimum user class to notify about      |  | 0, 1, 2, 3, 4, 5, 10 or 11<br>

` classnotiprotoflood = 3 `<br>

Value | InputType | Description
------ | ------ | ------
Minimum user class to notify about      |  | 0, 1, 2, 3, 4, 5, 10 or 11<br>

` classnotiauth = 3 `<br>

Value | InputType | Description
------ | ------ | ------
Minimum user class to notify about      |  | 0, 1, 2, 3, 4, 5, 10 or 11<br>

` classnotiwelcome = 3 `<br>

Value | InputType | Description
------ | ------ | ------
Minimum user class to notify about      |  | 0, 1, 2, 3, 4, 5, 10 or 11<br>

` classnotibotpm = 3 `<br>

Value | InputType | Description
------ | ------ | ------
Minimum user class to notify about      |  | 0, 1, 2, 3, 4, 5, 10 or 11<br>

` classnotihardban = 3 `<br>

Value | InputType | Description
------ | ------ | ------
Minimum user class to notify about      |  | 0, 1, 2, 3, 4, 5, 10 or 11<br>

` classnotiipwatch = 10 `<br>

Value | InputType | Description
------ | ------ | ------
Minimum user class to notify about      |  | 0, 1, 2, 3, 4, 5, 10 or 11<br>

` classnotiblist = 3 `<br>

Value | InputType | Description
------ | ------ | ------
Minimum user class to notify about      |  | 0, 1, 2, 3, 4, 5, 10 or 11<br>

` classnoticust = 0 `<br>

Value | InputType | Description
------ | ------ | ------
Minimum user class to notify about      |  | 0, 1, 2, 3, 4, 5, 10 or 11<br>

` classnotipeakuc = 0 `<br>

Value | InputType | Description
------ | ------ | ------
Minimum user class to notify about      |  | 0, 1, 2, 3, 4, 5, 10 or 11<br>

` classnotipeakts = 0 `<br>

Value | InputType | Description
------ | ------ | ------
Minimum user class to notify about      |  | 0, 1, 2, 3, 4, 5, 10 or 11<br>


` micheck = 1 `<br>

Value | InputType | Description
------ | ------ | ------
Forbidden MyInfo check is globally enabled |  | 0 or 1<br>

` micallall = 0 `<br>

Value | InputType | Description
------ | ------ | ------
Make MyInfo check much more intensive |  | 0 or 1<br>

` michnick = 1 `<br>

Value | InputType | Description
------ | ------ | ------
Forbidden          check is enabled |  | 0 or 1<br>

` michdesc = 0 `<br>

Value | InputType | Description
------ | ------ | ------
Forbidden          check is enabled |  | 0 or 1<br>

` michtag = 1 `<br>

Value | InputType | Description
------ | ------ | ------
Forbidden          check is enabled |  | 0 or 1<br>

` michconn = 0 `<br>

Value | InputType | Description
------ | ------ | ------
Forbidden          check is enabled |  | 0 or 1<br>

` michemail = 1 `<br>

Value | InputType | Description
------ | ------ | ------
Forbidden          check is enabled |  | 0 or 1<br>

` michshare = 0 `<br>

Value | InputType | Description
------ | ------ | ------
Forbidden          check is enabled |  | 0 or 1<br>

` michip = 0 `<br>

Value | InputType | Description
------ | ------ | ------
Forbidden          check is enabled |  | 0 or 1<br>

` michcc = 0 `<br>

Value | InputType | Description
------ | ------ | ------
Forbidden          check is enabled |  | 0 or 1<br>

` michdns = 0 `<br>

Value | InputType | Description
------ | ------ | ------
Forbidden          check is enabled |  | 0 or 1<br>

` michsup = 0 `<br>

Value | InputType | Description
------ | ------ | ------
Forbidden          check is enabled |  | 0 or 1<br>

` michver = 0 `<br>

Value | InputType | Description
------ | ------ | ------
Forbidden          check is enabled |  | 0 or 1<br>

` michfakenum = 0 `<br>

Value | InputType | Description
------ | ------ | ------
Forbidden          check is enabled |  | 0 or 1<br>

` michfakediv = 0 `<br>

Value | InputType | Description
------ | ------ | ------
Forbidden          check is enabled |  | 0 or 1<br>

` michclone = 1 `<br>

Value | InputType | Description
------ | ------ | ------
Forbidden          check is enabled |  | 0 or 1<br>

` michsameip = 1 `<br>

Value | InputType | Description
------ | ------ | ------
Forbidden          check is enabled |  | 0 or 1<br>

` minickmessage = Forbidden nick detected: * `<br>

Value | InputType | Description
------ | ------ | ------

` midescmessage = Forbidden description detected: * `<br>

Value | InputType | Description
------ | ------ | ------
Reason on forbidden           kick |  | "text"<br>

` mitagmessage = Forbidden tag detected: * `<br>

Value | InputType | Description
------ | ------ | ------
Reason on forbidden           kick |  | "text"<br>

` miconnmessage = Forbidden connection type detected: * `<br>

Value | InputType | Description
------ | ------ | ------
Reason on forbidden           kick |  | "text"<br>

` miemailmessage = Forbidden email detected: * `<br>

Value | InputType | Description
------ | ------ | ------
Reason on forbidden           kick |  | "text"<br>

` misharemessage = Forbidden share size detected: * `<br>

Value | InputType | Description
------ | ------ | ------
Reason on forbidden           kick |  | "text"<br>

` miipmessage = Forbidden IP address detected: * `<br>

Value | InputType | Description
------ | ------ | ------
Reason on forbidden           kick |  | "text"<br>

` miccmessage = Forbidden country code detected: * `<br>

Value | InputType | Description
------ | ------ | ------
Reason on forbidden           kick |  | "text"<br>

` midnsmessage = Forbidden DNS detected: * `<br>

Value | InputType | Description
------ | ------ | ------
Reason on forbidden           kick |  | "text"<br>

` misupmessage = Forbidden client supports detected: * `<br>

Value | InputType | Description
------ | ------ | ------
Reason on forbidden           kick |  | "text"<br>

` mivermessage = Forbidden NMDC version detected: * `<br>

Value | InputType | Description
------ | ------ | ------
Reason on forbidden           kick |  | "text"<br>

` mifakemessage = Fake share detected: * `<br>

Value | InputType | Description
------ | ------ | ------
Reason on forbidden           kick |  | "text"<br>

` miclonemessage = Clone of yourself detected: * `<br>

Value | InputType | Description
------ | ------ | ------
Reason on forbidden           kick |  | "text"<br>

` misameipmessage = Connection from same IP detected: * `<br>

Value | InputType | Description
------ | ------ | ------
Reason on forbidden           kick |  | "text"<br>

` mitbantime = 3h `<br>

Value | InputType | Description
------ | ------ | ------
Temporary ban time on bad MyInfo occurrence |  | #s, #m, #h, #d, #w #M or #y where # represents a number<br>

` miclonekicktime = 30m `<br>

Value | InputType | Description
------ | ------ | ------


` kickunkusers = 0 `<br>

Value | InputType | Description
------ | ------ | ------
Kick users who send unknown garbage protocol commands |  | 0 or 1<br>

` unkbeforelogin = 0 `<br>

Value | InputType | Description
------ | ------ | ------

` unktbantime = 3h `<br>

Value | InputType | Description
------ | ------ | ------
Temporary ban time for users who send unknown garbage protocol commands |  | #s, #m, #h, #d, #w #M or #y where # represents a number<br>

` unkkickreason = Unknown protocol command detected from your client: * `<br>

Value | InputType | Description
------ | ------ | ------
Reason on unknown protocol command kick |  | "text"<br>


` authrunning = 0 `<br>

Value | InputType | Description
------ | ------ | ------
IP authorization is enabled |  | 0 or 1<br>

` authmessage = Your IP doesn't match the authorization IP set for your nick. `<br>

Value | InputType | Description
------ | ------ | ------
Message on unauthorized connection |  | Text<br>


` regnewpubenable = 1 `<br>

Value | InputType | Description
------ | ------ | ------

` regnewpubmsgreg = Welcome our New Member: <nick> `<br>

Value | InputType | Description
------ | ------ | ------

` regnewpubmsgvip =  Welcome our New Member: <nick>`<br>

Value | InputType | Description
------ | ------ | ------

` regnewpubmsgop =  Welcome our New Member: <nick>`<br>

Value | InputType | Description
------ | ------ | ------

` regnewpubmsgcheef =  Welcome our New Member: <nick>`<br>

Value | InputType | Description
------ | ------ | ------

` regnewpubmsgadmin =  Welcome our New Member: <nick>`<br>

Value | InputType | Description
------ | ------ | ------

` regnewpubmsgmaster =  Welcome our New Member: <nick>`<br>

Value | InputType | Description
------ | ------ | ------


` regkickaction = 1 `<br>

Value | InputType | Description
------ | ------ | ------
Action on kick of registered user |  | 0, 1 or 2<br>

` regmechatcnt = 0 `<br>

Value | InputType | Description
------ | ------ | ------

` regmeuptime = 0.5 `<br>

Value | InputType | Description
------ | ------ | ------

` searchuptime = 0 `<br>

Value | InputType | Description
------ | ------ | ------

` searuptimeact = 0 `<br>

Value | InputType | Description
------ | ------ | ------

` showuseruptime = 1 `<br>

Value | InputType | Description
------ | ------ | ------


` custnickclass = 3 `<br>

Value | InputType | Description
------ | ------ | ------
Minimum class that is allowed to use custom nicks |  | 0, 1, 2, 3, 4, 5, 10 or 11<br>

` custlistclass = 0 `<br>

Value | InputType | Description
------ | ------ | ------
Minimum class that is allowed to use custom nicks |  | 0, 1, 2, 3, 4, 5, 10 or 11<br>

` custmaxlen = 64 `<br>

Value | InputType | Description
------ | ------ | ------
Maximum length for a custom nick |  | 3 to 64<br>

` savecustnicks = 1 `<br>

Value | InputType | Description
------ | ------ | ------
Save custom nicks when user logs out, hub is restarted, script is unloaded, or the feature is disabled |  | 0 or 1<br>


` opkeyclass = 11 `<br>

Value | InputType | Description
------ | ------ | ------

` opkeyshare = 0 `<br>

Value | InputType | Description
------ | ------ | ------

` opkeyself = 11 `<br>

Value | InputType | Description
------ | ------ | ------


` enablevipkick = 0 `<br>

Value | InputType | Description
------ | ------ | ------

` votekickclass = 11 `<br>

Value | InputType | Description
------ | ------ | ------

` votekickcount = 5 `<br>

Value | InputType | Description
------ | ------ | ------


` reluseclass = 0 `<br>

Value | InputType | Description
------ | ------ | ------
Minimum class that is allowed to use release list |  | 0, 1, 2, 3, 4, 5, 10 or 11<br>

` relmodclass = 3 `<br>

Value | InputType | Description
------ | ------ | ------

` welcomeclass = 3 `<br>

Value | InputType | Description
------ | ------ | ------
Minimum class that is allowed to use welcome messages |  | 0, 1, 2, 3, 4, 5, 10 or 11<br>

` offmsgclass = 3 `<br>

Value | InputType | Description
------ | ------ | ------
Minimum class that is allowed to use offline messenger |  | 0, 1, 2, 3, 4, 5, 10 or 11<br>

` mchistclass = 0 `<br>

Value | InputType | Description
------ | ------ | ------

` chatmodeclass = 3 `<br>

Value | InputType | Description
------ | ------ | ------

` sayclass = 3 `<br>

Value | InputType | Description
------ | ------ | ------
Minimum operator class that is allowed to use say command |  | 3, 4, 5, 10 or 11<br>

` clearclass = 3 `<br>

Value | InputType | Description
------ | ------ | ------


` chatrunning = 1 `<br>

Value | InputType | Description
------ | ------ | ------
Chatroom feature is enabled |  | 0 or 1<br>

` ccroomrunning = 0 `<br>

Value | InputType | Description
------ | ------ | ------

` ccroomstyle = # <cc> `<br>

Value | InputType | Description
------ | ------ | ------

` ccroomautocls = 3 `<br>

Value | InputType | Description
------ | ------ | ------

` ccroommancls = 3 `<br>

Value | InputType | Description
------ | ------ | ------

` roomusernotify = 1 `<br>

Value | InputType | Description
------ | ------ | ------

` chathistlimit = 300 `<br>

Value | InputType | Description
------ | ------ | ------

` chathistbotmsg = 1 `<br>

Value | InputType | Description
------ | ------ | ------

` chathistipclass = 11 `<br>

Value | InputType | Description
------ | ------ | ------


` remrunning = 1 `<br>

Value | InputType | Description
------ | ------ | ------
Reminder feature is enabled |  | 0 or 1<br>

` trigrunning = 0 `<br>

Value | InputType | Description
------ | ------ | ------
Trigger feature is enabled |  | 0 or 1<br>

` replrunning = 1 `<br>

Value | InputType | Description
------ | ------ | ------
Replace feature is enabled |  | 0 or 1<br>

` replprotect = 0 `<br>

Value | InputType | Description
------ | ------ | ------

` resprunning = 1 `<br>

Value | InputType | Description
------ | ------ | ------
Chat Responder feature is enabled |  | 0 or 1<br>

` respdelay = 1 `<br>

Value | InputType | Description
------ | ------ | ------


` newsclass = 0 `<br>

Value | InputType | Description
------ | ------ | ------
Minimum class to use hub news |  | 0, 1, 2, 3, 4, 5, 10 or 11<br>

` newsautolines = 0 `<br>

Value | InputType | Description
------ | ------ | ------


` chatrankclass = 1 `<br>

Value | InputType | Description
------ | ------ | ------
Minimum class to use chat ranks |  | 0, 1, 2, 3, 4, 5, 10 or 11<br>

` sharerankclass = 1 `<br>

Value | InputType | Description
------ | ------ | ------
Minimum class to use share ranks |  | 0, 1, 2, 3, 4, 5, 10 or 11<br>

` shareranmin = 500 `<br>

Value | InputType | Description
------ | ------ | ------
Minimum share in GiB to use share ranks |  | 1 to 1024<br>

` oprankclass = 3 `<br>

Value | InputType | Description
------ | ------ | ------
Minimum class to use operator ranks |  | 0, 1, 2, 3, 4, 5, 10 or 11<br>

` searrankclass = 3 `<br>

Value | InputType | Description
------ | ------ | ------

` wordrankclass = 3 `<br>

Value | InputType | Description
------ | ------ | ------
Minimum class to use word ranks |  | 0, 1, 2, 3, 4, 5, 10 or 11<br>

` wordranmin = 5 `<br>

Value | InputType | Description
------ | ------ | ------
Minimum length of a word to use in word ranks |  | 1 to 25<br>

` wordranmax = 25 `<br>

Value | InputType | Description
------ | ------ | ------
Maximum length of a word to use in word ranks |  | 1 to 100<br>

` ranklimit = 25 `<br>

Value | InputType | Description
------ | ------ | ------
Limit for rank lists |  | 1 to 999<br>

` ccstatsclass = 0 `<br>

Value | InputType | Description
------ | ------ | ------

` savecchistory = 0 `<br>

Value | InputType | Description
------ | ------ | ------


` histlimit = 500 `<br>

Value | InputType | Description
------ | ------ | ------
Maximum number of messages that can be stored for chat history |  | 0 to 999<br>

` histbotmsg = 1 `<br>

Value | InputType | Description
------ | ------ | ------
Log messages written from bot |  | 0 or 1<br>

` histautolines = 15 `<br>

Value | InputType | Description
------ | ------ | ------
Number of MC lines to automatically send on connect |  | 0 to 100<br>

` ophistautolines = 0 `<br>

Value | InputType | Description
------ | ------ | ------

` histautolinemax = 256 `<br>

Value | InputType | Description
------ | ------ | ------

` histautonewlinedel = 1 `<br>

Value | InputType | Description
------ | ------ | ------

` histshowipclass = 5 `<br>

Value | InputType | Description
------ | ------ | ------


` autoupdcheck = 24 `<br>

Value | InputType | Description
------ | ------ | ------

` addspecialver = 0 `<br>

Value | InputType | Description
------ | ------ | ------

` addledobot = 0 `<br>

Value | InputType | Description
------ | ------ | ------
Add Ledokol bot to user list |  | 0 or 1<br>

` ledobotnick = # Ledokol `<br>

Value | InputType | Description
------ | ------ | ------
Nick of Ledokol bot |  | Text<br>

` ledobotmail =  `<br>

Value | InputType | Description
------ | ------ | ------
Ledokol bot Email|  | Text<br>

` ledobotsize = -1 `<br>

Value | InputType | Description
------ | ------ | ------
Ledokol bot Share Size|  | Text<br>


` useextrafeed = 0 `<br>

Value | InputType | Description
------ | ------ | ------
Use another feed room instead of Ledokol bot or operators chat |  | 0 or 1<br>

` extrafeednick = # Feed `<br>

Value | InputType | Description
------ | ------ | ------
The nick of another feed room |  | Text<br>


` timebotint = 0 `<br>

Value | InputType | Description
------ | ------ | ------
Time interval in seconds |  | 0 to 86400<br>

` timebotnick = # %d/%m %H:%M `<br>

Value | InputType | Description
------ | ------ | ------
Defines how time bot nick will look |  | <br>

` fasttimebot = 0 `<br>

Value | InputType | Description
------ | ------ | ------


` srvtimediff = 0 `<br>

Value | InputType | Description
------ | ------ | ------
Server time zone difference in seconds |  | -43200 to 43200<br>

` longdateformat = %Y-%m-%d `<br>

Value | InputType | Description
------ | ------ | ------

` dateformat = %d/%m `<br>

Value | InputType | Description
------ | ------ | ------
Date format to use all over the script |  |<br>

` timeformat = %H:%M `<br>

Value | InputType | Description
------ | ------ | ------
Time format to use all over the script |  |<br>

` shrtuptimefmt = %s:%s:%s:%s:%s `<br>

Value | InputType | Description
------ | ------ | ------


` statscollint = 0 `<br>

Value | InputType | Description
------ | ------ | ------

` userrecmsg = New user record since <shortdate>: <old> -> <new> `<br>

Value | InputType | Description
------ | ------ | ------

` sharerecmsg = New share record since <shortdate>: <old> -> <new> `<br>

Value | InputType | Description
------ | ------ | ------


` rolltopicint = 0 `<br>

Value | InputType | Description
------ | ------ | ------

` rolltopicspace = 5 `<br>

Value | InputType | Description
------ | ------ | ------

` showtopicowner = 1 `<br>

Value | InputType | Description
------ | ------ | ------


` chatantiflood = 1 `<br>

Value | InputType | Description
------ | ------ | ------

` chatfloodallcount = 15 `<br>

Value | InputType | Description
------ | ------ | ------

` chatfloodallint = 10 `<br>

Value | InputType | Description
------ | ------ | ------

` chatfloodonecount = 10 `<br>

Value | InputType | Description
------ | ------ | ------

` chatfloodoneint = 120 `<br>

Value | InputType | Description
------ | ------ | ------

` chatfloodcount = 10 `<br>

Value | InputType | Description
------ | ------ | ------

` chatfloodint = 5 `<br>

Value | InputType | Description
------ | ------ | ------

` chatfloodaction = 0 `<br>

Value | InputType | Description
------ | ------ | ------

` chatfloodcmdgag = 0 `<br>

Value | InputType | Description
------ | ------ | ------

` ipconantiflint = 0 `<br>

Value | InputType | Description
------ | ------ | ------

` enablehardban = 0 `<br>

Value | InputType | Description
------ | ------ | ------

` useblacklist = 0 `<br>

Value | InputType | Description
------ | ------ | ------


` protofloodctmcnt = 0 `<br>

Value | InputType | Description
------ | ------ | ------

` protofloodctmint = 10 `<br>

Value | InputType | Description
------ | ------ | ------

` protofloodctmact = 0 `<br>

Value | InputType | Description
------ | ------ | ------


` enableuserlog = 1 `<br>

Value | InputType | Description
------ | ------ | ------

` ulogautoclean = 30 `<br>

Value | InputType | Description
------ | ------ | ------

` logallmyinfos = 1 `<br>

Value | InputType | Description
------ | ------ | ------

` enableipwatch = 1 `<br>

Value | InputType | Description
------ | ------ | ------


` chatcodeon = 0 `<br>

Value | InputType | Description
------ | ------ | ------

` chatcodeflag = 0 `<br>

Value | InputType | Description
------ | ------ | ------

` codemaxclass = 2 `<br>

Value | InputType | Description
------ | ------ | ------

` codelength = 4 `<br>

Value | InputType | Description
------ | ------ | ------

` codecharlist = AaBbCcDdEeFfGgHhIiJjKkLlMmNnOoPpQqRrSsTtUuVvWwXxYyZz123456789 `<br>

Value | InputType | Description
------ | ------ | ------

` codecharsep =  `<br>

Value | InputType | Description
------ | ------ | ------

` codetext = Please specify chat security code: <code> `<br>

Value | InputType | Description
------ | ------ | ------

` pmminclass = 0 `<br>

Value | InputType | Description
------ | ------ | ------


` ctmminclass = 1 `<br>

Value | InputType | Description
------ | ------ | ------

` ctmmsginterval = 300 `<br>

Value | InputType | Description
------ | ------ | ------

` ctmblockmsg = You aren't allowed to connect to other users. `<br>

Value | InputType | Description
------ | ------ | ------


` instusermenu = 0 `<br>

Value | InputType | Description
------ | ------ | ------

` instrcmenu = 0 `<br>

Value | InputType | Description
------ | ------ | ------

` usermenuname = .|  | Ledokol menu `<br>

Value | InputType | Description
------ | ------ | ------

` enablecmdlog = 1 `<br>

Value | InputType | Description
------ | ------ | ------


` funrandomchat = 0 `<br>

Value | InputType | Description
------ | ------ | ------
Fun random nick chat is enabled |  | 0 or 1 <br>

` useripsupport = 1 `<br>

Value | InputType | Description
------ | ------ | ------

` useripinchat = 0 `<br>

Value | InputType | Description
------ | ------ | ------
Show user IP in chat |  | 0 or 1 <br>

` tolowcharcase = 0 `<br>

Value | InputType | Description
------ | ------ | ------

` translitmode = 0 `<br>

Value | InputType | Description
------ | ------ | ------

` langfileprefix =  `<br>

Value | InputType | Description
------ | ------ | ------
Prefix for translation file |  | <br>


* Set any class variable to 11 to disable the function.
* Make sure that everything equivalent and above scanbelowclass are trusted classes.
* 0 means disabled and 1 means enabled in 0 or 1 variables.
* All changes takes effect immediately, no restart is required.
* Read here about asterisk support.
* Some variables can be set to empty values, which allows for example the possibility of permanent ban.