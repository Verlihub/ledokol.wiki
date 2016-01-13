# Ledokol Operator Commands<br>
### AntiSpam
` !antiadd <lre> <priority> <action> <flags> ` : Add antispam entry<br>
` !antilist ` : Antispam list<br>
` !antidel <lre> ` : Delete antispam entry<br>
` !antiexadd <lre> ` : Add antispam exception entry<br>
` !antiexlist ` : Antispam exception list<br>
` !antiexdel <lre> ` : Delete antispam exception entry<br>
### Search Filters
` !sefiadd <lre> <priority> <action> <type> ` : Add search filter<br>
` !sefilist ` : Search filter list<br>
` !sefidel <lre> ` : Delete search filter<br>
` !sefiexadd <lre> ` : Add search filter exception entry<br>
` !sefiexlist ` : Search filter exception list<br>
` !sefiexdel <lre> ` : Delete search filter exception entry<br>
### MyInfo Filters
` !myinfadd <type> <"lre"> ["time"] ["note"] ` : Add MyINFO entry<br>
` !myinflist <type> ` : MyINFO list<br>
` !myinfdel <type> <lre> ` : Delete MyINFO entry<br>
### Protection??
` !protadd <lre> ` : Add protection entry<br>
` !protlist ` : Protection list<br>
` !protdel <lre> ` : Delete protection entry<br>
### IP Authorization
` !authadd <nick> <lre> ` : Add IP authorization entry<br>
` !authmod <identifier> <lre> ` : Modify IP authorization entry<br>
` !authlist ` : IP authorization list<br>
` !authdel <identifier> ` : Delete authorization entry<br>
###  Ranks
` !myoprank ` : Your operator rank<br>
` !ranexadd <nick> ` : Add rank exception<br>
` !ranexlist ` : Rank exception list<br>
` !ranexdel <nick> ` : Delete rank exception<br>
` !randel <type> <value> ` : Remove user or word from rank list<br>
` !ranclean <type> <limit> ` : Clean up ranks<br>
<br>
` !wmforce <type> <nick> [message] ` : Force welcome message for user<br>
` !wmlist ` : Welcome message list<br>
` !wmdel <nick> ` : Delete user and his welcome messages<br>
<br>
` !chatadd <nick> <description> <minclass> <maxclass> <cc> ` : Add chatroom<br>
` !chatlist ` : Chatroom list<br>
` !chatdel <nick> ` : Delete chatroom<br>
` !acreadd <cc> <nick> ` : Add automatic country chatroom entrance<br>
` !acrelist ` : Automatic country chatroom entrance list<br>
` !acredel <identifier> ` : Delete automatic country chatroom entrance<br>
<br>
` !remadd <identifier> <content> <minclass> <maxclass> <destination> <interval> ` : Add reminder<br>
` !remlist ` : Reminder list<br>
` !remshow <identifier> ` : Reminder preview<br>
` !remdel <identifier> ` : Delete reminder<br>
<br>
` !trigadd <identifier> <"content"> <minclass> <maxclass> ` : Add trigger<br>
` !triglist ` : Trigger list<br>
` !trigdel <identifier> ` : Delete trigger<br>
<br>
` !nopmadd <nick> <action> <maxclass> <reason> ` : Add blocked PM entry<br>
` !nopmlist ` : List of blocked PM entries<br>
` !nopmdel <nick> ` : Delete blocked PM entry<br>
<br>
` !rcmenuadd <"menu"> <"command"> <type> <context> <order> <minclass> <maxclass> ` : Add right click menu item<br>
` !rcmenulist ` : List of right click menu items<br>
` !rcmenudel <identifier> ` : Delete right click menu item<br>
` !rcmenuord <identifier> <order> ` : Reorder right click menu item<br>
` !rcmenuoff <identifier> ` : Disable or enable right click menu item<br>
<br>
` !ipwatadd <lre> <"reason"> <result> ` : Add IP watch entry<br>
` !ipwatlist ` : List of IP watch entries<br>
` !ipwatdel <lre> ` : Delete IP watch entry<br>
<br>
` !hban <lre> <"reason"> ` : Add hard IP ban entry<br>
` !hbans ` : List of hard IP ban entries<br>
` !hunban <lre> ` : Delete hard IP ban entry<br>
<br>
` !newsadd <string> ` : Add news item<br>
` !newsdel <date> ` : Delete news items<br>
<br>
` !repladd <"lre"> <"replace"> <maxclass> [flags] ` : Add chat replacer<br>
` !repllist ` : Chat replacer list<br>
` !repldel <identifier> ` : Delete chat replacer<br>
` !replexadd <nick or ip> ` : Add chat replacer exception<br>
` !replexlist ` : Chat replacer exception list<br>
` !replexdel <nick or ip> ` : Delete chat replacer exception<br>
<br>
` !respadd <"lre"> <"reply"> <maxclass> ` : Add chat responder<br>
` !resplist ` : Main chat responder list<br>
` !respdel <identifier> ` : Delete chat responder<br>
` !respexadd <nick or ip> ` : Add chat responder exception<br>
` !respexlist ` : Chat responder exception list<br>
` !respexdel <nick or ip> ` : Delete chat responder exception<br>
<br>
` !offlist ` : List stored offline messages<br>
` !offdel <date> ` : Delete offline messages by date<br>
` !offclean ` : Delete all offline messages<br>
<br>
` !ophistory <lines> ` : Operator chat history<br>
` !histdel <text> ` : Delete history messages by text<br>
` !histclean ` : Delete all history messages<br>
<br>
` !cmndset <command> <command> ` : Customize script command<br>
` !cmndshow ` : Show custom script commands<br>
` !cmndreset ` : Reset all custom commands<br>
` !clog <lines> ` : Command logger<br>
` !cmndadd <lre> <class> ` : Add command permission<br>
` !cmndlist ` : Command permission list<br>
` !cmnddel <lre> ` : Delete command permission<br>
` !cmndexadd <lre> ` : Add command notification exception<br>
` !cmndexlist ` : Command notification exception list<br>
` !cmndexdel <lre> ` : Delete command notification exception<br>
<br>
` !rename <real> <nick> ` : Force custom nick for user<br>
` !custdel <nick> ` : Delete custom nick<br>
<br>
` !regname <nick> <nick> ` : Change nick of a registered user<br>
` !reglist <class> <offset> ` : List of registered users by class<br>
` !regfind <nick> ` : Search in registered users list<br>
` !regstats ` : Registered users list statistics<br>
<br>
` !hubadd <address> <"name"> <"owner"> ` : Add friendly hub<br>
` !hubdel <address> ` : Delete friendly hub<br>
<br>
` !mode <lre> <mode> ` : Force chat mode for user<br>
` !mode ` : Chat mode user list<br>
` !say <nick> <message> ` : Speak from other nick<br>
` !clear ` : Clear main chat<br>
<br>
` !gagipadd <lre> <flags> ` : Add IP gag<br>
` !gagiplist ` : IP gag list<br>
` !gagipdel <lre or *> ` : Delete IP gag<br>
<br>
` !gagccadd <lre> <flags> ` : Add country code gag<br>
` !gagcclist ` : Country code gag list<br>
` !gagccdel <lre or *> ` : Delete country code gag<br>
<br>
` !userinfo <nick> ` : User information<br>
` !ipinfo <ip> ` : IP information<br>
` !ulog <type> <string> <lines> ` : Search in user log<br>
` !seen <type> <text> ` : http://www.te-home.net/?do=hublist user lookup<br>
<br>
` !votekickdel <nick> ` : Clear kick votes for user<br>
` !votekicklist ` : Vote kick list<br>
<br>
` !avstats [nick] ` : Antivirus statistics<br>
` !avdetforce <nick> ` : Force infected user detection<br>
` !avdbfind <type> <item> ` : Search in AVDB<br>
<br>
` !dropip <ip> ` : Drop users with IP<br>
` !oldclean <type> <days or *> [class] ` : Clean up tables<br>
` !readlog <file> <lines> ` : Read hub logs<br>
` !lretoplain <lre> ` : Convert LRE to plain text<br>
<br>
` !ledoconf ` : Script configuration variables<br>
` !ledoset <variable> <value> ` : Change configuration variable<br>
` !ledover [force|dev] ` : Perform script update<br>
` !ledohelp ` : This list of commands<br>
` !ledostats ` : Ledokol statistics<br>
<br>
 .:: Experts only:<br>
<br>
` !ledokoluninstallisconfirmed ` : Remove all Ledokol tables and files<br>