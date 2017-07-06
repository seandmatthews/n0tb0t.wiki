chat command: User input in a text stream read by the bot that provokes code execution.

    i.e.    Metruption: !ogod words
            n0tb0t: words have offended Metruption's sensible whatever.

            discordman123: !queue https://www.youtube.com/watch?v=dQw4w9WgXcQ
            n0tb0t: Added Rick Astley - Never Gonna Give You Up to the song queue. Requested by @discordman123

command module: A python module which is executed when n0tb0t recieves a chat command.
(what imports them? is it service or bot)

command: An encapsulation of the two above. Used to refer to a chat command and its associated command module together as a whole.


bot: This refers to some bot and is intentionally very vague. For use in casual or nontechnical conversation where semantics aren't critical enough to warrent being more specific.

    i.e. Hey guys I'm going to go work on the bot.

bot class: A python class that manages multiple concurrently running service classes.


service: An external service that n0tb0t interfaces with using a service class.

    i.e. twitch, discord, beam

service class: A python class that manages n0tb0t's interactions with various servies.

    i.e.    the twitch service class manages n0tb0t's interactions with the twitch service.
            the discord service class manages n0tb0t's interactions with the discord service.
