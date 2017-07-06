# Vocab
This page contains definitions of various terms, contributors are advised to use these terms when communicating with other contributors while developing n0tb0t to improve technical clarity of communications.

### Command

**chat command**: User input in a text stream read by the bot that provokes code execution.

    i.e.    Metruption: !ogod words
            n0tb0t: words have offended Metruption's sensible whatever.

            discordman123: !queue https://www.youtube.com/watch?v=dQw4w9WgXcQ
            n0tb0t: Added Rick Astley - Never Gonna Give You Up to the song queue. Requested by @discordman123


**command module**: A python module which is executed when n0tb0t recieves a chat command.
(what imports them? is it service or bot)

**command**: An encapsulation of the two above. Used to refer to a chat command and its associated command module together as a whole.

### Bot

**bot**: This refers to some bot and is intentionally very vague. For use in casual or nontechnical conversation where semantics aren't critical enough to warrent being more specific.

    i.e.    Hey guys I'm going to go work on the bot.

**bot class**: A python class that manages multiple concurrently running service classes.

### Service

**service**: An external service that n0tb0t interfaces with using a service class.

    i.e.    twitch, discord, beam


**service class**: A python class that manages n0tb0t's interactions with various servies.

    i.e.    the twitch service class manages n0tb0t's interactions with the twitch service.
            the discord service class manages n0tb0t's interactions with the discord service.

### Message

**chat message**: A message sent by either a user or bot to a service.

**bot message**: A message sent by a bot to a service.

**user message**: A message sent by a user to a service.

**message class**: A python class containing useful information about a chat message.

    i.e.    the generic message class contains information about a chat message relevant to every service class
            the twitch message class contains information relevant only to the twitch service

