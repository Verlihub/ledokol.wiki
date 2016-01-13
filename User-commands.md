# User Commands
## Ledokol Operator Chat Commands
` !gagipadd <lre> <flags> ` <br> Add IP gag<br><br>
` !gagiplist ` <br> IP gag list<br><br><br><br>
` !gagipdel <lre or *> ` <br> Delete IP gag<br><br>
` !gagccadd <lre> <flags> ` <br> Add country code gag<br><br>
` !gagcclist ` <br> Country code gag list<br><br>
` !gagccdel <lre or *> ` <br> Delete country code gag<br><br>
## User Info
` !userinfo <nick> ` <br> User information<br><br>
` !ipinfo <ip> ` <br> IP information<br><br>
` !ulog <type> <string> <lines> ` <br> Search in user log<br><br>
` !seen <type> <text> ` <br> http://www.te-home.net/?do=hublist user lookup<br><br>
## Vote Kick
` !votekickdel <nick> ` <br> Clear kick votes for user<br><br>
` !votekicklist ` <br> Vote kick list<br><br>
## Table Functions
` !dropip <ip> ` <br> Drop users with IP<br><br>
` !oldclean <type> <days or *> [class] ` <br> Clean up tables<br><br>
` !readlog <file> <lines> ` <br> Read hub logs<br><br>
` !lretoplain <lre> ` <br> Convert LRE to plain text<br><br>
## Custom UserName
  !rename <real> <nick> ` <br> Force custom nick for user<br><br>
` !custdel <nick> ` <br> Delete custom nick<br><br>
## Rename User
` !regname <nick> <nick> ` <br> Change nick of a registered user<br><br>
` !reglist <class> <offset> ` <br> List of registered users by class<br><br>
` !regfind <nick> ` <br> Search in registered users list<br><br>
` !regstats ` <br> Registered users list statistics<br><br>
## Private Message Blocks
` !nopmadd <nick> <action> <maxclass> <reason> ` <br> Add blocked PM entry<br><br>
` !nopmlist ` <br> List of blocked PM entries<br><br>
` !nopmdel <nick> ` <br> Delete blocked PM entry<br><br>
## Authorized User IP
` !authadd <nick> <lre> ` <br> Add IP authorization entry<br><br>
` !authmod <identifier> <lre> ` <br> Modify IP authorization entry<br><br>
` !authlist ` <br> IP authorization list<br><br>
` !authdel <identifier> ` <br> Delete authorization entry<br><br>
## User Ranks
` !myoprank ` <br> Your operator rank<br><br>
` !ranexadd <nick> ` <br> Add rank exception<br><br>
` !ranexlist ` <br> Rank exception list<br><br>
` !ranexdel <nick> ` <br> Delete rank exception<br><br>
` !randel <type> <value> ` <br> Remove user or word from rank list<br><br>
` !ranclean <type> <limit> ` <br> Clean up ranks<br><br>
# Ledokol User Commands
## User Ranks
`+mychatrank - Your chat rank`<br>
`+mysharerank - Your share rank`<br>
`+chatranks - Top 25 chat rankers`<br>
`+shareranks - Top 25 share rankers`<br>
`+opranks - Top 25 operator rankers`<br>
`+searranks - Top 25 search requests`<br>
`+wordranks - Top 25 used words`<br>
`+cclive - Live user location statistics by country`<br>
`+citylive <cc> - Live user location statistics by city`<br>
`+cchist - All time user location statistics`<br>
## Releases
`+reladd <"name"> <"category"> [tth] - Add new release`<br>
`+reldel <type> <name> - Delete releases`<br>
`+rellist <type> <lines> [category or publisher] - List of available releases`<br>
`+relfind <name> - Find release by name or category`<br>

`+wmset <type> [message] - Set your welcome message`<br>
`+wmshow - Show your welcome messages`<br>

`+nick [nick] - Set custom nick for yourself`<br>
`+realnick <nick> - Get user's real nick`<br>
`+custlist - Custom nick list`<br>

`+history <lines> - Main chat history`<br>
`+myhistory <lines> - Your main chat history`<br>

`+votekick <nick> - Vote for user to be kicked`<br>
`+mode <mode> - Set your chat mode`<br>
`+offmsg <nick> <message> - Offline message to user`<br>
`+calculate <equation> - Calculate an equation`<br>
`+news <lines> - Read hub news`<br>
`+showtopic - Current topic`<br>
`+showhubs - Show friendly hubs`