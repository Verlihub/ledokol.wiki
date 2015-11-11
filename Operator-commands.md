* !antiadd \<lre\> \<priority\> \<action\> \<flags\> - Add antispam entry
* !antilist - Antispam list
* !antidel \<lre\> - Delete antispam entry
* !antiexadd \<lre\> - Add antispam exception entry
* !antiexlist - Antispam exception list
* !antiexdel \<lre\> - Delete antispam exception entry

* !sefiadd \<lre\> \<priority\> \<action\> \<type\> - Add search filter
* !sefilist - Search filter list
* !sefidel \<lre\> - Delete search filter
* !sefiexadd \<lre\> - Add search filter exception entry
* !sefiexlist - Search filter exception list
* !sefiexdel \<lre\> - Delete search filter exception entry

* !myinfadd \<type\> \<"lre"\> ["time"] ["note"] - Add MyINFO entry
* !myinflist \<type\> - MyINFO list
* !myinfdel \<type\> \<lre\> - Delete MyINFO entry

* !protadd \<lre\> - Add protection entry
* !protlist - Protection list
* !protdel \<lre\> - Delete protection entry

* !authadd \<nick\> \<lre\> - Add IP authorization entry
* !authmod \<identifier\> \<lre\> - Modify IP authorization entry
* !authlist - IP authorization list
* !authdel \<identifier\> - Delete authorization entry

* !myoprank - Your operator rank
* !ranexadd \<nick\> - Add rank exception
* !ranexlist - Rank exception list
* !ranexdel \<nick\> - Delete rank exception
* !randel \<type\> \<value\> - Remove user or word from rank list
* !ranclean \<type\> \<limit\> - Clean up ranks

* !wmforce \<type\> \<nick\> [message] - Force welcome message for user
* !wmlist - Welcome message list
* !wmdel \<nick\> - Delete user and his welcome messages

* !chatadd \<nick\> \<description\> \<minclass\> \<maxclass\> \<cc\> - Add chatroom
* !chatlist - Chatroom list
* !chatdel \<nick\> - Delete chatroom
* !acreadd \<cc\> \<nick\> - Add automatic country chatroom entrance
* !acrelist - Automatic country chatroom entrance list
* !acredel \<identifier\> - Delete automatic country chatroom entrance

* !remadd \<identifier\> \<content\> \<minclass\> \<maxclass\> \<destination\> \<interval\> - Add reminder
* !remlist - Reminder list
* !remshow \<identifier\> - Reminder preview
* !remdel \<identifier\> - Delete reminder

* !trigadd \<identifier\> \<"content"\> \<minclass\> \<maxclass\> - Add trigger
* !triglist - Trigger list
* !trigdel \<identifier\> - Delete trigger

* !nopmadd \<nick\> \<action\> \<maxclass\> \<reason\> - Add blocked PM entry
* !nopmlist - List of blocked PM entries
* !nopmdel \<nick\> - Delete blocked PM entry

* !rcmenuadd \<"menu"\> \<"command"\> \<type\> \<context\> \<order\> \<minclass\> \<maxclass\> - Add right click menu item
* !rcmenulist - List of right click menu items
* !rcmenudel \<identifier\> - Delete right click menu item
* !rcmenuord \<identifier\> \<order\> - Reorder right click menu item

* !ipwatadd \<lre\> \<"reason"\> \<result\> - Add IP watch entry
* !ipwatlist - List of IP watch entries
* !ipwatdel \<lre\> - Delete IP watch entry

* !hban \<lre\> \<"reason"\> - Add hard IP ban entry
* !hbans - List of hard IP ban entries
* !hunban \<lre\> - Delete hard IP ban entry

* !newsadd \<string\> - Add news item
* !newsdel \<date\> - Delete news items

* !repladd \<"lre"\> \<"replace"\> \<maxclass\> [flags] - Add chat replacer
* !repllist - Chat replacer list
* !repldel \<identifier\> - Delete chat replacer
* !replexadd \<nick or ip\> - Add chat replacer exception
* !replexlist - Chat replacer exception list
* !replexdel \<nick or ip\> - Delete chat replacer exception

* !respadd \<"lre"\> \<"reply"\> \<maxclass\> - Add chat responder
* !resplist - Main chat responder list
* !respdel \<identifier\> - Delete chat responder
* !respexadd \<nick or ip\> - Add chat responder exception
* !respexlist - Chat responder exception list
* !respexdel \<nick or ip\> - Delete chat responder exception

* !offlist - List stored offline messages
* !offdel \<date\> - Delete offline messages by date
* !offclean - Delete all offline messages

* !ophistory \<lines\> - Operator chat history
* !histdel \<text\> - Delete history messages by text
* !histclean - Delete all history messages

* !cmndset \<command\> \<command\> - Customize script command
* !cmndshow - Show custom script commands
* !cmndreset - Reset all custom commands
* !clog \<lines\> - Command logger
* !cmndadd \<lre\> \<class\> - Add command permission
* !cmndlist - Command permission list
* !cmnddel \<lre\> - Delete command permission
* !cmndexadd \<lre\> - Add command notification exception
* !cmndexlist - Command notification exception list
* !cmndexdel \<lre\> - Delete command notification exception

* !rename \<real\> \<nick\> - Force custom nick for user
* !custdel \<nick\> - Delete custom nick

* !regname \<nick\> \<nick\> - Change nick of a registered user
* !reglist \<class\> \<offset\> - List of registered users by class
* !regfind \<nick\> - Search in registered users list
* !regstats - Registered users list statistics

* !hubadd \<address\> \<"name"\> \<"owner"\> - Add friendly hub
* !hubdel \<address\> - Delete friendly hub

* !mode \<lre\> \<mode\> - Force chat mode for user
* !mode - Chat mode user list
* !say \<nick\> \<message\> - Speak from other nick
* !clear - Clear main chat

* !gagipadd \<lre\> \<flags\> - Add IP gag
* !gagiplist - IP gag list
* !gagipdel \<lre or *\> - Delete IP gag

* !gagccadd \<lre\> \<flags\> - Add country code gag
* !gagcclist - Country code gag list
* !gagccdel \<lre or *\> - Delete country code gag

* !ui \<nick\> - User information
* !ipinfo \<ip\> - IP information
* !ulog \<type\> \<string\> \<lines\> - Search in user log
* !seen \<type\> \<text\> - http://www.te-home.net/?do=hublist user lookup

* !votekickdel \<nick\> - Clear kick votes for user
* !votekicklist - Vote kick list

* !avstats [nick] - Antivirus statistics
* !avdetforce \<nick\> - Force infected user detection
* !avdbfind \<type\> \<item\> - Search in AVDB

* !dropip \<ip\> - Drop users with IP
* !oldclean \<type\> \<days or *\> [class] - Clean up tables
* !readlog \<file\> \<lines\> - Read hub logs
* !lretoplain \<lre\> - Convert LRE to plain text

* !ledoconf - Script configuration variables
* !ledoset \<variable\> \<value\> - Change configuration variable
* !ledover [force|dev] - Perform script update
* !ledohelp - This list of commands
* !ledostats - Ledokol statistics