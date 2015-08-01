# Core functionality

Plugin | Links | Description
---|---|---
areas            | [Forum](http://nwnx.org/phpBB2/viewtopic.php?t=1244) | Load new area resrefs (.are and .git) at runtime, by means of ResMan.
chat             | [Forum](http://nwnx.org/phpBB2/viewtopic.php?t=490) | Run a script on chat message events, optionally suppress & modify messages.
extend           | - | Hides/modifies various [intrinsics](https://github.com/NWNX/nwnx2-linux/blob/master/plugins/extend/nwnx2.example.ini).
fixes            | - | Modify ability & skill limits and hard-caps.
funcs            | - | Helpers exposing internal nwserver functionality.
functions        | - | Old plugin version of funcs with overlapping functionality. Will eventually be merged into funcs.
funcsext         | [Forum](http://nwnx.org/phpBB2/viewtopic.php?t=1360) | More advanced helpers.
hashset          | - | Simple hash/map support for nwscript.
mhash            | - | Wraps libmash for fast hash generation, adds support for mcrypt and mcrypt-keygen.
mnx              | - | (not recommended unless you have a very specific usecase) Allows asynchronous communication with external processes over udp.
names            | [Forum](http://nwnx.org/phpBB2/viewtopic.php?t=547) | Set displayed player/creature names per-client.
optimizations    | - | A experimental plugin that may increase server performance by 20% in background load and up to several times (eliminating lag) in certain situations.
profiler         | [Forum](http://nwnx.org/phpBB2/viewtopic.php?t=509) | A simple script profiler providing periodic logging of runtime vs calls for script and script partials.
reset            | [Forum](http://nwnx.org/phpBB2/viewtopic.php?t=529) | Simple server reset plugin.
resman           | [Forum](http://nwnx.org/phpBB2/viewtopic.php?t=490) | Load resrefs (gff files) at runtime from the filesystem, or via Plugin Interlink.
serverlist       | - | Expose server to the new replacement masterserver.
statsd           | - | Allows efficient sending of timing/counter data to a statsd.
structs          | [Forum](http://nwnx.org/phpBB2/viewtopic.php?t=818) | Low-level access to effect & itemproperty memory structures.
system           | [Forum](http://nwnx.org/phpBB2/viewtopic.php?t=1512) | System-level utility functions: File reading/writing, server shutdown, etc. Use with care!
tmi              | [Forum](http://nwnx.org/phpBB2/viewtopic.php?t=860) | Increase the TMI cutoff limit for scripts.
tweaks           | - | Currently does nothing.
vaultster        | [Forum](http://nwnx.org/phpBB2/viewtopic.php?t=1388), [Forum](http://nwnx.org/phpBB2/viewtopic.php?t=1513) | Inter-server player character sharing system.
visibility       | [Forum](http://nwnx.org/phpBB2/viewtopic.php?t=1585) | Override object visibility - globally (always visible/invisible by default) or per player

# Event handlers

Plugin | Links | Description
---|---|---
dmactions    | [Forum](http://nwnx.org/phpBB2/viewtopic.php?t=1372) | Hook various actions performed by DM clients (like give XP), optionally suppress.
events       | - | Hook various events performed by clients (like Stealth Mode), optionally suppress.

# Combat system/Ruleset modifications

Plugin | Links | Description
---|---|---
defenses     | [Forum](http://nwnx.org/phpBB2/viewtopic.php?t=1185) | 
spells       | [Forum](http://nwnx.org/phpBB2/viewtopic.php?t=1240) | 
weapons      | [Forum](http://nwnx.org/phpBB2/viewtopic.php?t=1175) | 

# Database connectors

Plugin |  Links | Description
---|---|---
odmbc      | - | Provides support for sqlite3, mysql and postgres, including [SCO/RCO](SCORCO) support.

# Language hooks & support

Plugin |  Links | Description
---|---|---
lua        | [Forum](http://nwnx.org/phpBB2/viewtopic.php?t=1724) | Embedded lua interpreter
jvm        | [Forum](http://nwnx.org/phpBB2/viewtopic.php?t=1478) | Embedded jvm with [ResMan](ResMan) and [SCO/RCO](SCORCO) support
ruby       | [Forum](http://nwnx.org/phpBB2/viewtopic.php?t=1114) | Embedded ruby 1.9/2.0 interpreter
leto       | - | Leto support (not recommended except for legacy support). ***unmaintained***

# Clientside extensions

Plugin |  Links | Description
---|---|---
connect    | [Forum](http://nwnx.org/phpBB2/viewtopic.php?t=1937) | Connector plugin for [NWNCX](NWNCX).

# Out-of-tree plugins
A list of plugins that are out of tree, but may still be of interest.

Plugin |  Links | Description
---|---|---
haks       | [Forum](http://nwnx.org/phpBB2/viewtopic.php?t=1878) | Control visibility of Haks and the TLK on player login
redis      | [Forum](http://nwnx.org/phpBB2/viewtopic.php?t=2074) | redis connector with two-way pubsub, [ResMan](ResMan) and [SCO/RCO](SCORCO) support