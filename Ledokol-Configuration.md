# Ledokol Configuration
` mincommandclass = 3 ` : Minimum operator class that can use Ledokol operator commands :: 3, 4, 5 or 10<br>
` minusrcommandclass = 0 ` : Minimum user class that can use Ledokol user commands :: 0, 1, 2, 3, 4, 5 or 10<br>
` commandstopm = 1 ` : Ledokol command output destination is PM :: 0 or 1<br>
<br>
` scanbelowclass = 2 ` : Class below this will be scanned for different actions that are enabled :: 1, 2, 3, 4, 5 or 10<br>
` thirdacttime = 1d ` : Temporary ban time for 3'rd action :: #s, #m, #h, #d, #w
#M or #y where # represents a number<br>
` seventhacttime =  ` : Temporary ban time for 7'th action :: #s, #m, #h, #d, #w
#M or #y where # represents a number<br>
` sixthactaddr = someothergreat.hub:411 ` : Redirect address for 6'th action :: Hub address<br>
` ninthactrepmsg = Sorry. I won't be spamming this hub again. ` : <br>
<br>
` enableantispam = 1 ` : Antispam is enabled :: 0 or 1<br>
` antispamdebug = 0 ` : Antispam is DeBug enabled :: 0 or 1<br>
` antibelowclass = 2 ` : <br>
` allowspamtoops = 0 ` : <br>
` checkcmdspam = 1 ` : <br>
` antikreason = Spam detected: * ` : Reason that is used on antispam kick and temporary ban action ::"text"<br>
` antimessage = Your message wasn't sent due to spam detection. Please contact the hub administration if you disagree with this decision. ` : Message that appears to user on spam occurrence :: Text<br>
<br>
` enablesearfilt = 1 ` : Search filter is enabled :: 0 or 1<br>
` sefireason = Forbidden search request detected: * ` : Reason that is used on search filter kick and temporary ban
action<br>
` searfiltmsg = Your search request is forbidden and therefore discarded: * ` : Message that appears on filtered search<br>
<br>
` avsearchint = 30 ` : <br>
` avfilediff = 256 ` : <br>
` avfilecount = 30 ` : <br>
` avuserfree = 180 ` : <br>
` avfeedverb = 2 ` : <br>
` avsendtodb = 1 ` : <br>
` avdbloadint = 30 ` : <br>
` avrandrequest = 1 ` : <br>
` avsearservaddr =  ` : <br>
` avsearservport = 4112 ` : <br>
` avdetaction = 1 ` : <br>
` avkicktext = Virus spreaders are not welcome here _ban_30d ` : <br>
<br>
` classnotianti = 3 ` : <br>
` classnotiex = 3 ` : <br>
` classnotisefi = 3 ` : <br>
` classnotiav = 3 ` : <br>
` classnotimich = 3 ` : <br>
` classnotiflood = 3 ` : <br>
` classnotigagip = 3 ` : <br>
` classnoticom = 5 ` : <br>
` classnotisay = 3 ` : <br>
` classnotirepl = 3 ` : <br>
` classnotikick = 3 ` : <br>
` classnotiban = 3 ` : <br>
` classnotireg = 3 ` : <br>
` classnoticonfig = 5 ` : <br>
` classnotiredir = 5 ` : <br>
` classnotibadctm = 11 ` : <br>
` classnotiunk = 3 ` : <br>
` classnotioff = 3 ` : <br>
` classnotiledoact = 5 ` : <br>
` classnotiprotoflood = 3 ` : <br>
` classnotiauth = 3 ` : <br>
` classnotiwelcome = 3 ` : <br>
` classnotibotpm = 3 ` : <br>
` classnotihardban = 3 ` : <br>
` classnotiipwatch = 10 ` : <br>
` classnotiblist = 3 ` : <br>
` classnoticust = 0 ` : <br>
` classnotipeakuc = 0 ` : <br>
` classnotipeakts = 0 ` : <br>
<br>
` micheck = 1 ` : <br>
` micallall = 0 ` : <br>
` michnick = 1 ` : <br>
` michdesc = 0 ` : <br>
` michtag = 1 ` : <br>
` michconn = 0 ` : <br>
` michemail = 1 ` : <br>
` michshare = 0 ` : <br>
` michip = 0 ` : <br>
` michcc = 0 ` : <br>
` michdns = 0 ` : <br>
` michsup = 0 ` : <br>
` michver = 0 ` : <br>
` michfakenum = 0 ` : <br>
` michfakediv = 0 ` : <br>
` michclone = 1 ` : <br>
` michsameip = 1 ` : <br>
` minickmessage = Forbidden nick detected: * ` : <br>
` midescmessage = Forbidden description detected: * ` : <br>
` mitagmessage = Forbidden tag detected: * ` : <br>
` miconnmessage = Forbidden connection type detected: * ` : <br>
` miemailmessage = Forbidden email detected: * ` : <br>
` misharemessage = Forbidden share size detected: * ` : <br>
` miipmessage = Forbidden IP address detected: * ` : <br>
` miccmessage = Forbidden country code detected: * ` : <br>
` midnsmessage = Forbidden DNS detected: * ` : <br>
` misupmessage = Forbidden client supports detected: * ` : <br>
` mivermessage = Forbidden NMDC version detected: * ` : <br>
` mifakemessage = Fake share detected: * ` : <br>
` miclonemessage = Clone of yourself detected: * ` : <br>
` misameipmessage = Connection from same IP detected: * ` : <br>
` mitbantime = 3h ` : <br>
` miclonekicktime = 30m ` : <br>
<br>
` kickunkusers = 0 ` : <br>
` unkbeforelogin = 0 ` : <br>
` unktbantime = 3h ` : <br>
` unkkickreason = Unknown protocol command detected from your client: * ` : <br>
<br>
` authrunning = 0 ` : <br>
` authmessage = Your IP doesn't match the authorization IP set for your nick. ` : <br>
<br>
` regnewpubenable = 1 ` : <br>
` regnewpubmsgreg = Welcome our New Member: <nick> ` : <br>
` regnewpubmsgvip =  Welcome our New Member: <nick>` : <br>
` regnewpubmsgop =  Welcome our New Member: <nick>` : <br>
` regnewpubmsgcheef =  Welcome our New Member: <nick>` : <br>
` regnewpubmsgadmin =  Welcome our New Member: <nick>` : <br>
` regnewpubmsgmaster =  Welcome our New Member: <nick>` : <br>
<br>
` regkickaction = 1 ` : Action on kick of registered user :: 0, 1 or 2<br>
` regmechatcnt = 0 ` : <br>
` regmeuptime = 0.5 ` : <br>
` searchuptime = 0 ` : <br>
` searuptimeact = 0 ` : <br>
` showuseruptime = 1 ` : <br>
<br>
` custnickclass = 3 ` : <br>
` custlistclass = 0 ` : <br>
` custmaxlen = 64 ` : <br>
` savecustnicks = 1 ` : <br>
<br>
` opkeyclass = 11 ` : <br>
` opkeyshare = 0 ` : <br>
` opkeyself = 11 ` : <br>
<br>
` enablevipkick = 0 ` : <br>
` votekickclass = 11 ` : <br>
` votekickcount = 5 ` : <br>
<br>
` reluseclass = 0 ` : <br>
` relmodclass = 3 ` : <br>
` welcomeclass = 3 ` : <br>
` offmsgclass = 3 ` : <br>
` mchistclass = 0 ` : <br>
` chatmodeclass = 3 ` : <br>
` sayclass = 3 ` : <br>
` clearclass = 3 ` : <br>
<br>
` chatrunning = 1 ` : <br>
` ccroomrunning = 0 ` : <br>
` ccroomstyle = # <cc> ` : <br>
` ccroomautocls = 3 ` : <br>
` ccroommancls = 3 ` : <br>
` roomusernotify = 1 ` : <br>
` chathistlimit = 300 ` : <br>
` chathistbotmsg = 1 ` : <br>
` chathistipclass = 11 ` : <br>
<br>
` remrunning = 1 ` : <br>
` trigrunning = 0 ` : <br>
` replrunning = 1 ` : <br>
` replprotect = 0 ` : <br>
` resprunning = 1 ` : <br>
` respdelay = 1 ` : <br>
<br>
` newsclass = 0 ` : <br>
` newsautolines = 0 ` : <br>
<br>
` chatrankclass = 1 ` : <br>
` sharerankclass = 1 ` : <br>
` shareranmin = 500 ` : <br>
` oprankclass = 3 ` : <br>
` searrankclass = 3 ` : <br>
` wordrankclass = 3 ` : <br>
` wordranmin = 5 ` : <br>
` wordranmax = 25 ` : <br>
` ranklimit = 25 ` : <br>
` ccstatsclass = 0 ` : <br>
` savecchistory = 0 ` : <br>
<br>
` histlimit = 500 ` : <br>
` histbotmsg = 1 ` : <br>
` histautolines = 15 ` : <br>
` ophistautolines = 0 ` : <br>
` histautolinemax = 256 ` : <br>
` histautonewlinedel = 1 ` : <br>
` histshowipclass = 5 ` : <br>
<br>
` autoupdcheck = 24 ` : <br>
` addspecialver = 0 ` : <br>
` addledobot = 0 ` : <br>
` ledobotnick = # Ledokol ` : <br>
` ledobotmail =  ` : <br>
` ledobotsize = -1 ` : <br>
<br>
` useextrafeed = 0 ` : <br>
` extrafeednick = # Feed ` : <br>
<br>
` timebotint = 0 ` : <br>
` timebotnick = # %d/%m %H:%M ` : <br>
` fasttimebot = 0 ` : <br>
<br>
` srvtimediff = 0 ` : <br>
` longdateformat = %Y-%m-%d ` : <br>
` dateformat = %d/%m ` : <br>
` timeformat = %H:%M ` : <br>
` shrtuptimefmt = %s:%s:%s:%s:%s ` : <br>
<br>
` statscollint = 0 ` : <br>
` userrecmsg = New user record since <shortdate>: <old> -> <new> ` : <br>
` sharerecmsg = New share record since <shortdate>: <old> -> <new> ` : <br>
<br>
` rolltopicint = 0 ` : <br>
` rolltopicspace = 5 ` : <br>
` showtopicowner = 1 ` : <br>
<br>
` chatantiflood = 1 ` : <br>
` chatfloodallcount = 15 ` : <br>
` chatfloodallint = 10 ` : <br>
` chatfloodonecount = 10 ` : <br>
` chatfloodoneint = 120 ` : <br>
` chatfloodcount = 10 ` : <br>
` chatfloodint = 5 ` : <br>
` chatfloodaction = 0 ` : <br>
` chatfloodcmdgag = 0 ` : <br>
` ipconantiflint = 0 ` : <br>
` enablehardban = 0 ` : <br>
` useblacklist = 0 ` : <br>
<br>
` protofloodctmcnt = 0 ` : <br>
` protofloodctmint = 10 ` : <br>
` protofloodctmact = 0 ` : <br>
<br>
` enableuserlog = 1 ` : <br>
` ulogautoclean = 30 ` : <br>
` logallmyinfos = 1 ` : <br>
` enableipwatch = 1 ` : <br>
<br>
` chatcodeon = 0 ` : <br>
` chatcodeflag = 0 ` : <br>
` codemaxclass = 2 ` : <br>
` codelength = 4 ` : <br>
` codecharlist = AaBbCcDdEeFfGgHhIiJjKkLlMmNnOoPpQqRrSsTtUuVvWwXxYyZz123456789 ` : <br>
` codecharsep =  ` : <br>
` codetext = Please specify chat security code: <code> ` : <br>
` pmminclass = 0 ` : <br>
<br>
` ctmminclass = 1 ` : <br>
` ctmmsginterval = 300 ` : <br>
` ctmblockmsg = You aren't allowed to connect to other users. ` : <br>
<br>
` instusermenu = 0 ` : <br>
` instrcmenu = 0 ` : <br>
` usermenuname = .:: Ledokol menu ` : <br>
` enablecmdlog = 1 ` : <br>
<br>
` funrandomchat = 0 ` : <br>
` useripsupport = 1 ` : <br>
` useripinchat = 0 ` : <br>
` tolowcharcase = 0 ` : <br>
` translitmode = 0 ` : <br>
` langfileprefix =  ` : <br>
<br>