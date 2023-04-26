## Scarlet & Violet OT Capabilities

Code was referenced from genning feature on [Sinthrill](https://github.com/Sinthrill/SysSwapBot.NET) and given additional features.
This OT code is currently tailored for [SphealBot](https://github.com/ElySkye/SphealBot.NET) and must be changed on your own to suit your own needs.

When a pokemon can be OT swapped, the following will be changed:

* OT Gender (Swaps to trade partner's)
* TID (Swaps to trade partner's)
* SID (Swaps to trade partner's)
* Language (Swaps to trade partner's)
* OT Name (Swaps to trade partner's)
* Version (Either Scarlet or Violet)
* Nickname clear (For users on a different language to the bot)
* Shinyness (Will reset Shiny PID if the mon is Shiny)
* Encryption Constant (EC) - Will be rerolled to a random one to ensure it's not a clone
* Checksum Refresh (To ensure it's not a clone)

Should an attempt fail (Did not pass Legality Check), the original PK9 file is sent instead

## Additional Features

* If the user was not on trade cooldown and the trade did not fully complete, their cooldown will not be set
* If the user is on trade cooldown and attempts to connect during it, their cooldown timer will reset back to 0 out of whatever it's meant to be (Essentially soft-ban them from connecting till cooldown is fully up from the last connection)
* Able to accept a 2nd Ledy Species
* Block Nickname clear for item distributions (Default: Finizen)
* Block Nickname clear for certain Dittos (Default: Destiny Marked ones)
* Maintains form for Dunsparce (2/3 Segment) & Tandemaus (Family of 3/4) for eggs or wild encounters
* Allows Raid mons (7 Star raids) to OT change
* Prevents certain OT names from being OT swapped
* Whitelisting of users for Favoritism (Allows users that are whitelisted to have no cooldown regardless of cooldown set)