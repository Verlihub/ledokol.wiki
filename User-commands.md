# Ledokol Operator User Commands
` !gagipadd <lre> <flags> ` <br> Add IP gag<br><br>
` !gagiplist ` <br> IP gag list<br><br>
` !gagipdel <lre or *> ` <br> Delete IP gag<br><br>
` !gagccadd <lre> <flags> ` <br> Add country code gag<br><br>
` !gagcclist ` <br> Country code gag list<br><br>
` !gagccdel <lre or *> ` <br> Delete country code gag<br><br>
## User Info
` !userinfo <nick> ` <br> User information<br><br>
` !ipinfo <ip> ` <br> IP information<br><br>
` !ulog <type> <string> <lines> ` <br> Search in user log<br><br>
` !seen <type> <text> ` <br> http://www.te-home.net/?do=hublist user lookup<br><br>
## Bans and Kicks
### Hard Bans
` !hban <lre> <"reason"> ` <br> Add hard IP ban entry<br><br>
` !hbans ` <br> List of hard IP ban entries<br><br>
` !hunban <lre> ` <br> Delete hard IP ban entry<br>
### Vote Kick
` !votekickdel <nick> ` <br> Clear kick votes for user<br><br>
` !votekicklist ` <br> Vote kick list<br><br>
` !votekick <nick> ` <br> Vote for user to be kicked<br><br>
## Table Functions
` !dropip <ip> ` <br> Drop users with IP<br><br>
` !oldclean <type> <days or *> [class] ` <br> Clean up tables<br><br>
` !readlog <file> <lines> ` <br> Read hub logs<br><br>
` !lretoplain <lre> ` <br> Convert LRE to plain text<br><br>
## Rename User
### Custom UserName
` !rename <real> <nick> ` <br> Force custom nick for user<br><br>
` !custdel <nick> ` <br> Delete custom nick<br>
` !nick [nick] ` <br> Set custom nick for yourself<br><br>
` !realnick <nick> ` <br> Get user's real nick<br><br>
` !custlist ` <br> Custom nick list<br><br>
### Rename User
` !regname <nick> <nick> ` <br> Change nick of a registered user<br><br>
` !reglist <class> <offset> ` <br> List of registered users by class<br><br>
` !regfind <nick> ` <br> Search in registered users list<br><br>
` !regstats ` <br> Registered users list statistics<br>
## Private Message Blocks
` !nopmadd <nick> <action> <maxclass> <reason> ` <br> Add blocked PM entry<br><br>
` !nopmlist ` <br> List of blocked PM entries<br><br>
` !nopmdel <nick> ` <br> Delete blocked PM entry<br>
## Authorized User IP
` !authadd <nick> <lre> ` <br> Add IP authorization entry<br><br>
` !authmod <identifier> <lre> ` <br> Modify IP authorization entry<br><br>
` !authlist ` <br> IP authorization list<br><br>
` !authdel <identifier> ` <br> Delete authorization entry<br>
## User Ranks
` !myoprank ` <br> Your operator rank<br><br>
` !ranexadd <nick> ` <br> Add rank exception<br><br>
` !ranexlist ` <br> Rank exception list<br><br>
` !ranexdel <nick> ` <br> Delete rank exception<br><br>
` !randel <type> <value> ` <br> Remove user or word from rank list<br><br>
` !ranclean <type> <limit> ` <br> Clean up ranks<br>
` !mychatrank ` <br> Your chat rank<br><br>
` !mysharerank ` <br> Your share rank<br><br>
` !chatranks ` <br> Top 25 chat rankers<br><br>
` !shareranks ` <br> Top 25 share rankers<br><br>
` !opranks ` <br> Top 25 operator rankers<br><br>
` !searranks ` <br> Top 25 search requests<br><br>
` !wordranks ` <br> Top 25 used words<br><br>
` !cclive ` <br> Live user location statistics by country<br><br>
` !citylive <cc> ` <br> Live user location statistics by city<br><br>
` !cchist ` <br> All time user location statistics<br><br>
## Watch User IP
` !ipwatadd <lre> <"reason"> <result> ` <br> Add IP watch entry<br><br>
` !ipwatlist ` <br> List of IP watch entries<br><br>
` !ipwatdel <lre> ` <br> Delete IP watch entry<br>
# Ledokol User Commands
## User Ranks
`+mychatrank <br> Your chat rank<br>
`+mysharerank <br> Your share rank<br>
`+chatranks <br> Top 25 chat rankers<br>
`+shareranks <br> Top 25 share rankers<br>
`+opranks <br> Top 25 operator rankers<br>
`+searranks <br> Top 25 search requests<br>
`+wordranks <br> Top 25 used words<br>
`+cclive <br> Live user location statistics by country<br>
`+citylive <cc> <br> Live user location statistics by city<br>
`+cchist <br> All time user location statistics<br>
## Releases List
`+reladd <"name"> <"category"> [tth]` <br> Add new release<br>
`+reldel <type> <name>` <br> Delete releases<br>
`+rellist <type> <lines> [category or publisher]` <br> List of available releases<br>
`+relfind <name>` <br> Find release by name or category<br>
## User Messages
`+wmset <type> [message]` <br> Set your welcome message<br>
`+wmshow` <br> Show your welcome messages<br>
`+offmsg <nick> <message>` <br> Offline message to user<br>
## User Custom Nicks
`+nick [nick]` <br> Set custom nick for yourself<br>
`+realnick <nick>` <br> Get user's real nick<br>
`+custlist` <br> Custom nick list<br>
## History
`+history <lines>` <br> Main chat history<br>
`+myhistory <lines>` <br> Your main chat history<br>
## Other User Commands
`+votekick <nick>` <br> Vote for user to be kicked<br>
`+mode <mode>` <br> Set your chat mode<br>
`+calculate <equation>` <br> Calculate an equation<br>
## Hub Information
`+news <lines>` <br> Read hub news<br>
`+showtopic` <br> Current topic<br>
`+showhubs` <br> Show friendly hubs`