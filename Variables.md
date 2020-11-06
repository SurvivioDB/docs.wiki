SOON.TM :) - These variables are for the surviv.io StatsBot. These docs are WIP, will format and make them look pretty in future.

s.updater add <name|topic> <channel|role> Event: {event.name}: {event.time}  
s.updater add <name|topic> <channel|role> Members: {server.members.online.size}/{server.members.size}

You can group variables together to either be added together or randomize if there is a variable string in group:  
numbers: {server.humans.size server.robots.size} - adds humans and robots together since all variables are numbers 
strings: {server.human.size event.name} - by default it will cycle through in order, you can make it randomized with --random  

{server.channel.\<channelID\>.chatters.messages} - total messages in channel today  
{server.channel.\<channelID\>.chatters.messages} - total messages in channel today  
{server.channel.\<channelID\>.chatters.messages.rate} - messages per updater interval(what is set with --interval when first setting channel/role up) ie MPM  
{server.channel.\<channelID\>.chatters.today} - total unique users in the chat today  
{server.channel.\<channelID\>.chatters.recent} - total unique users in the chat recently within past 15 minutes  
{server.channel.\<channelID\>.chatters.hot} - adds 🔥 to channel(or w/e type was used) when chatters.recent is greater than or equal to 15 and rate is greater than 50.  

{survivio.version}  
{survivio.event.name}  
{survivio.event.time}  
{survivio.event.desc}  
{survivio.season}  
{survivio.season.date}  
{survivio.season.time}  
{survivio.season.time24}  
{survivio.season.date.time}  
{survivio.season.date.time24}  
{survivio.players}  
{survivio.players.na}   
{survivio.players.sa}  
{survivio.players.eu}  
{survivio.players.as}  
{survivio.players.kr}  

{topic.question}  
{topic.advice}  
{topic.survivio.question}  
{topic.survivio.tip}  
{topic.survivio.lore}  

{color red} - {var.color red var.color blue var.color orange} works for roles only, allows to change the color of the role, can use multiple to randomize  

{covid.total.confirmed}  
{covid.total.recovered}  
{covid.total.critical}  
{covid.total.deaths}  
{covid.total.lastChange}  
{covid.total.lastUpdate}  

{string} - ex {string i like hotpockets string they are delicious}  
// sub time variables can be interchanged countdown.date.end.time e.t.c or date.time  
{countdown} - ex {countdown in 12 hour} ex2 {countdown next week 3pm toronto}  
{countdown.end.date.time}  
{countdown.end.date.time24}  
{countdown.date.time}  
{countdown.date.time24}  
{countdown.end.time24}  
{countdown.end.time}  
{countdown.end.date}  
{countdown.time}  
{countdown.time24}  
{countdown.date}  
{countdown.end}  

{time - ex {time toronto}  
{time24}  
{time.date}  
{time24.date}  
{date}  
{date.time}  
{date.time24}  

{bot.mention}  
{bot.id}  
{bot.tag}  
{bot.username}  
{bot.nickname}  
{bot.avatar}  
{bot.roles.size}  
{bot.prefix}  
{bot.joined}  
{bot.joined.ago}  

{server.name}  
{server.id}  
{server.region}  
{server.icon}  
{server.prefix}  
{server.created}  
{server.created.ago}  
{server.vanity.url}  
{server.vanity.use}  
{server.verification_level}  
{server.notification_level}  

{server.owner.mention}  
{server.owner.id}  
{server.owner.username}  
{server.owner.nickname}  
{server.owner.tag}  
{server.owner.avatar}  
{server.owner.roles.size}  
{server.owner.joined}  
{server.owner.joined.ago}  

{server.channels.size}  
{server.channels.text.size}  
{server.channels.voice.size}  
{server.channels.category.size}  

{server.channel.\<channelID\>.mention}  
{server.channel.\<channelID\>.name}  
{server.channel.\<channelID\>.id}  
{server.channel.\<channelID\>.created}  
{server.channel.\<channelID\>.created.ago}  
{server.channel.\<channelID\>.bitrate}  
{server.channel.\<channelID\>.members.size}  
{server.channel.\<channelID\>.humans.size}  
{server.channel.\<channelID\>.robots.size}  

{server.role.\<roleID\>.mention}  
{server.role.\<roleID\>.id}  
{server.role.\<roleID\>.name}  
{server.role.\<roleID\>.created}  
{server.role.\<roleID\>.created.ago}  
{server.role.\<roleID\>.members.size}  
{server.role.\<roleID\>.humans.size}  
{server.role.\<roleID\>.robots.size}  

{server.member.\<memberID\>.mention}  
{server.member.\<memberID\>.id}  
{server.member.\<memberID\>.username}  
{server.member.\<memberID\>.nickname}  
{server.member.\<memberID\>.tag}  
{server.member.\<memberID\>.avatar}  
{server.member.\<memberID\>.roles.size}  
{server.member.\<memberID\>.created}  
{server.member.\<memberID\>.created.ago}  
{server.member.\<memberID\>.joined}  
{server.member.\<memberID\>.joined.ago}  

{server.members.size}  
{server.members.online.size}  
{server.members.offline.size}  
{server.members.dnd.size}  
{server.members.idle.size}  
{server.members.voice.size}  
{server.members.roles.size}  

{server.humans.size}  
{server.humans.online.size}  
{server.humans.offline.size}  
{server.humans.dnd.size}  
{server.humans.idle.size}  
{server.humans.voice.size}  
{server.humans.roles.size}  

{server.robots.size}  
{server.robots.online.size}  
{server.robots.offline.size}  
{server.robots.dnd.size}  
{server.robots.idle.size}  
{server.robots.voice.size}  
{server.robots.roles.size}  