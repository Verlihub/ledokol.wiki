# Ledokol Configuration
` mincommandclass = 3 ` <br> Minimum operator class that can use Ledokol operator commands <br><br> 3, 4, 5 or 10<br>
` minusrcommandclass = 0 ` <br> Minimum user class that can use Ledokol user commands <br><br> 0, 1, 2, 3, 4, 5 or 10<br>
` commandstopm = 1 ` <br> Ledokol command output destination is PM <br><br> 0 or 1<br>
<br>
` scanbelowclass = 2 ` <br> Class below this will be scanned for different actions that are enabled <br><br> 1, 2, 3, 4, 5 or 10<br>
` thirdacttime = 1d ` <br> Temporary ban time for 3rd action <br><br> #s, #m, #h, #d, #w #M or #y where # represents a number<br>
` seventhacttime =  ` <br> Temporary ban time for 7th action <br><br> #s, #m, #h, #d, #w #M or #y where # represents a number<br>
` sixthactaddr = someothergreat.hub<br>411 ` <br> Redirect address for 6th action <br><br> Hub address<br>
` ninthactrepmsg = Sorry. I won't be spamming this hub again. ` <br> <br>
<br>
` enableantispam = 1 ` <br> Antispam is enabled <br><br> 0 or 1<br>
` antispamdebug = 0 ` <br> Antispam is DeBug enabled <br><br> 0 or 1<br>
` antibelowclass = 2 ` <br> <br>
` allowspamtoops = 0 ` <br> <br>
` checkcmdspam = 1 ` <br> <br>
` antikreason = Spam detected<br> * ` <br> Reason that is used on antispam kick and temporary ban action <br><br>"text"<br>
` antimessage = Your message wasn't sent due to spam detection. Please contact the hub administration if you disagree with this decision. ` <br> Message that appears to user on spam occurrence <br><br> Text<br>
<br>
` enablesearfilt = 1 ` <br> Search filter is enabled <br><br> 0 or 1<br>
` sefireason = Forbidden search request detected<br> * ` <br> Reason that is used on search filter kick and temporary ban
action<br>
` searfiltmsg = Your search request is forbidden and therefore discarded<br> * ` <br> Message that appears on filtered search<br>
<br>
` avsearchint = 30 ` <br> <br>
` avfilediff = 256 ` <br> <br>
` avfilecount = 30 ` <br> <br>
` avuserfree = 180 ` <br> <br>
` avfeedverb = 2 ` <br> <br>
` avsendtodb = 1 ` <br> <br>
` avdbloadint = 30 ` <br> <br>
` avrandrequest = 1 ` <br> <br>
` avsearservaddr =  ` <br> <br>
` avsearservport = 4112 ` <br> <br>
` avdetaction = 1 ` <br> <br>
` avkicktext = Virus spreaders are not welcome here _ban_30d ` <br> <br>
<br>
` classnotianti = 3 ` <br> <br>
` classnotiex = 3 ` <br> <br>
` classnotisefi = 3 ` <br> <br>
` classnotiav = 3 ` <br> <br>
` classnotimich = 3 ` <br> <br>
` classnotiflood = 3 ` <br> <br>
` classnotigagip = 3 ` <br> <br>
` classnoticom = 5 ` <br> <br>
` classnotisay = 3 ` <br> <br>
` classnotirepl = 3 ` <br> <br>
` classnotikick = 3 ` <br> <br>
` classnotiban = 3 ` <br> <br>
` classnotireg = 3 ` <br> <br>
` classnoticonfig = 5 ` <br> <br>
` classnotiredir = 5 ` <br> <br>
` classnotibadctm = 11 ` <br> <br>
` classnotiunk = 3 ` <br> <br>
` classnotioff = 3 ` <br> <br>
` classnotiledoact = 5 ` <br> <br>
` classnotiprotoflood = 3 ` <br> <br>
` classnotiauth = 3 ` <br> <br>
` classnotiwelcome = 3 ` <br> <br>
` classnotibotpm = 3 ` <br> <br>
` classnotihardban = 3 ` <br> <br>
` classnotiipwatch = 10 ` <br> <br>
` classnotiblist = 3 ` <br> <br>
` classnoticust = 0 ` <br> <br>
` classnotipeakuc = 0 ` <br> <br>
` classnotipeakts = 0 ` <br> <br>
<br>
` micheck = 1 ` <br> <br>
` micallall = 0 ` <br> <br>
` michnick = 1 ` <br> <br>
` michdesc = 0 ` <br> <br>
` michtag = 1 ` <br> <br>
` michconn = 0 ` <br> <br>
` michemail = 1 ` <br> <br>
` michshare = 0 ` <br> <br>
` michip = 0 ` <br> <br>
` michcc = 0 ` <br> <br>
` michdns = 0 ` <br> <br>
` michsup = 0 ` <br> <br>
` michver = 0 ` <br> <br>
` michfakenum = 0 ` <br> <br>
` michfakediv = 0 ` <br> <br>
` michclone = 1 ` <br> <br>
` michsameip = 1 ` <br> <br>
` minickmessage = Forbidden nick detected<br> * ` <br> <br>
` midescmessage = Forbidden description detected<br> * ` <br> <br>
` mitagmessage = Forbidden tag detected<br> * ` <br> <br>
` miconnmessage = Forbidden connection type detected<br> * ` <br> <br>
` miemailmessage = Forbidden email detected<br> * ` <br> <br>
` misharemessage = Forbidden share size detected<br> * ` <br> <br>
` miipmessage = Forbidden IP address detected<br> * ` <br> <br>
` miccmessage = Forbidden country code detected<br> * ` <br> <br>
` midnsmessage = Forbidden DNS detected<br> * ` <br> <br>
` misupmessage = Forbidden client supports detected<br> * ` <br> <br>
` mivermessage = Forbidden NMDC version detected<br> * ` <br> <br>
` mifakemessage = Fake share detected<br> * ` <br> <br>
` miclonemessage = Clone of yourself detected<br> * ` <br> <br>
` misameipmessage = Connection from same IP detected<br> * ` <br> <br>
` mitbantime = 3h ` <br> <br>
` miclonekicktime = 30m ` <br> <br>
<br>
` kickunkusers = 0 ` <br> <br>
` unkbeforelogin = 0 ` <br> <br>
` unktbantime = 3h ` <br> <br>
` unkkickreason = Unknown protocol command detected from your client<br> * ` <br> <br>
<br>
` authrunning = 0 ` <br> <br>
` authmessage = Your IP doesn't match the authorization IP set for your nick. ` <br> <br>
<br>
` regnewpubenable = 1 ` <br> <br>
` regnewpubmsgreg = Welcome our New Member<br> <nick> ` <br> <br>
` regnewpubmsgvip =  Welcome our New Member<br> <nick>` <br> <br>
` regnewpubmsgop =  Welcome our New Member<br> <nick>` <br> <br>
` regnewpubmsgcheef =  Welcome our New Member<br> <nick>` <br> <br>
` regnewpubmsgadmin =  Welcome our New Member<br> <nick>` <br> <br>
` regnewpubmsgmaster =  Welcome our New Member<br> <nick>` <br> <br>
<br>
` regkickaction = 1 ` <br> Action on kick of registered user <br><br> 0, 1 or 2<br>
` regmechatcnt = 0 ` <br> <br>
` regmeuptime = 0.5 ` <br> <br>
` searchuptime = 0 ` <br> <br>
` searuptimeact = 0 ` <br> <br>
` showuseruptime = 1 ` <br> <br>
<br>
` custnickclass = 3 ` <br> <br>
` custlistclass = 0 ` <br> <br>
` custmaxlen = 64 ` <br> <br>
` savecustnicks = 1 ` <br> <br>
<br>
` opkeyclass = 11 ` <br> <br>
` opkeyshare = 0 ` <br> <br>
` opkeyself = 11 ` <br> <br>
<br>
` enablevipkick = 0 ` <br> <br>
` votekickclass = 11 ` <br> <br>
` votekickcount = 5 ` <br> <br>
<br>
` reluseclass = 0 ` <br> <br>
` relmodclass = 3 ` <br> <br>
` welcomeclass = 3 ` <br> <br>
` offmsgclass = 3 ` <br> <br>
` mchistclass = 0 ` <br> <br>
` chatmodeclass = 3 ` <br> <br>
` sayclass = 3 ` <br> <br>
` clearclass = 3 ` <br> <br>
<br>
` chatrunning = 1 ` <br> <br>
` ccroomrunning = 0 ` <br> <br>
` ccroomstyle = # <cc> ` <br> <br>
` ccroomautocls = 3 ` <br> <br>
` ccroommancls = 3 ` <br> <br>
` roomusernotify = 1 ` <br> <br>
` chathistlimit = 300 ` <br> <br>
` chathistbotmsg = 1 ` <br> <br>
` chathistipclass = 11 ` <br> <br>
<br>
` remrunning = 1 ` <br> <br>
` trigrunning = 0 ` <br> <br>
` replrunning = 1 ` <br> <br>
` replprotect = 0 ` <br> <br>
` resprunning = 1 ` <br> <br>
` respdelay = 1 ` <br> <br>
<br>
` newsclass = 0 ` <br> <br>
` newsautolines = 0 ` <br> <br>
<br>
` chatrankclass = 1 ` <br> <br>
` sharerankclass = 1 ` <br> <br>
` shareranmin = 500 ` <br> <br>
` oprankclass = 3 ` <br> <br>
` searrankclass = 3 ` <br> <br>
` wordrankclass = 3 ` <br> <br>
` wordranmin = 5 ` <br> <br>
` wordranmax = 25 ` <br> <br>
` ranklimit = 25 ` <br> <br>
` ccstatsclass = 0 ` <br> <br>
` savecchistory = 0 ` <br> <br>
<br>
` histlimit = 500 ` <br> <br>
` histbotmsg = 1 ` <br> <br>
` histautolines = 15 ` <br> <br>
` ophistautolines = 0 ` <br> <br>
` histautolinemax = 256 ` <br> <br>
` histautonewlinedel = 1 ` <br> <br>
` histshowipclass = 5 ` <br> <br>
<br>
` autoupdcheck = 24 ` <br> <br>
` addspecialver = 0 ` <br> <br>
` addledobot = 0 ` <br> <br>
` ledobotnick = # Ledokol ` <br> <br>
` ledobotmail =  ` <br> <br>
` ledobotsize = -1 ` <br> <br>
<br>
` useextrafeed = 0 ` <br> <br>
` extrafeednick = # Feed ` <br> <br>
<br>
` timebotint = 0 ` <br> <br>
` timebotnick = # %d/%m %H<br>%M ` <br> <br>
` fasttimebot = 0 ` <br> <br>
<br>
` srvtimediff = 0 ` <br> <br>
` longdateformat = %Y-%m-%d ` <br> <br>
` dateformat = %d/%m ` <br> <br>
` timeformat = %H<br>%M ` <br> <br>
` shrtuptimefmt = %s<br>%s<br>%s<br>%s<br>%s ` <br> <br>
<br>
` statscollint = 0 ` <br> <br>
` userrecmsg = New user record since <shortdate><br> <old> -> <new> ` <br> <br>
` sharerecmsg = New share record since <shortdate><br> <old> -> <new> ` <br> <br>
<br>
` rolltopicint = 0 ` <br> <br>
` rolltopicspace = 5 ` <br> <br>
` showtopicowner = 1 ` <br> <br>
<br>
` chatantiflood = 1 ` <br> <br>
` chatfloodallcount = 15 ` <br> <br>
` chatfloodallint = 10 ` <br> <br>
` chatfloodonecount = 10 ` <br> <br>
` chatfloodoneint = 120 ` <br> <br>
` chatfloodcount = 10 ` <br> <br>
` chatfloodint = 5 ` <br> <br>
` chatfloodaction = 0 ` <br> <br>
` chatfloodcmdgag = 0 ` <br> <br>
` ipconantiflint = 0 ` <br> <br>
` enablehardban = 0 ` <br> <br>
` useblacklist = 0 ` <br> <br>
<br>
` protofloodctmcnt = 0 ` <br> <br>
` protofloodctmint = 10 ` <br> <br>
` protofloodctmact = 0 ` <br> <br>
<br>
` enableuserlog = 1 ` <br> <br>
` ulogautoclean = 30 ` <br> <br>
` logallmyinfos = 1 ` <br> <br>
` enableipwatch = 1 ` <br> <br>
<br>
` chatcodeon = 0 ` <br> <br>
` chatcodeflag = 0 ` <br> <br>
` codemaxclass = 2 ` <br> <br>
` codelength = 4 ` <br> <br>
` codecharlist = AaBbCcDdEeFfGgHhIiJjKkLlMmNnOoPpQqRrSsTtUuVvWwXxYyZz123456789 ` <br> <br>
` codecharsep =  ` <br> <br>
` codetext = Please specify chat security code<br> <code> ` <br> <br>
` pmminclass = 0 ` <br> <br>
<br>
` ctmminclass = 1 ` <br> <br>
` ctmmsginterval = 300 ` <br> <br>
` ctmblockmsg = You aren't allowed to connect to other users. ` <br> <br>
<br>
` instusermenu = 0 ` <br> <br>
` instrcmenu = 0 ` <br> <br>
` usermenuname = .<br><br> Ledokol menu ` <br> <br>
` enablecmdlog = 1 ` <br> <br>
<br>
` funrandomchat = 0 ` <br> <br>
` useripsupport = 1 ` <br> <br>
` useripinchat = 0 ` <br> <br>
` tolowcharcase = 0 ` <br> <br>
` translitmode = 0 ` <br> <br>
` langfileprefix =  ` <br> <br>
<br>