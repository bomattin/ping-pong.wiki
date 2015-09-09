This RFC contains a recommendation for a reusable standardized data format for game and client updates.

The key words "MUST", "MUST NOT", "REQUIRED", "SHALL", "SHALL
      NOT", "SHOULD", "SHOULD NOT", "RECOMMENDED",  "MAY", and
      "OPTIONAL" in this document are to be interpreted as described in
      [RFC 2119](https://www.ietf.org/rfc/rfc2119.txt).

## Why
In order to increase modularity of a game's code, including separation of client and server programs, a standard protocol for communication is necessary. Existing application-layer protocols incur too much overhead and not enough utility for our needs, which follow:

Goals for the proposed protocol are:

* **Lightweight**: Exactly as much data as needed and no more.
* **Self-contained**: Transmit as much information about an Action in one Message as possible
* **Efficient**: Small packet size, in pure bytes for ease of server and client-side processing.
* **Resilient**: A lost or malformed packet will be handled by the server, and is not breaking.

Non-goals are:
* **Data integrity**: Following a common design pattern among games, dropped packets are not game breaking. 

## What
The proposed Generic Game Server Messaging Protocol (or GGMP) defines an application-layer protocol which sits atop TCP, UDP, or rUDP. The GGMP defines _Messages_ of 10 bytes in length designed to communicate changes in game state between server and client. A message contains information about Actors, Actions, and Conditions of those Actions. These items are known as Message Components.

|Byte Range|Component|Description|Accepted Values|REQUIRED|
|---|---|---|---|---|
|9|Header|A simple flag indicating a GGMP message|0xFF|Yes|
|8|Client ID|Identifier used for game client sending message|0x00 - 0x0F|Yes|
|7-4|Message ID|Identifier used for individual messages from a client| 0x0000 - 0xFFFF|No|
|3|Actor ID|Identifier used for actor.|0x00 - 0xFF|Yes|
|2|Action ID|Identifier used for action|0x00 - 0xFF|Yes|
|1|Action Condition 1| Essentially an optional parameter for an action|0x00 - 0xFF|No|
|0|Action Condition 2| .. |0x00 - 0xFF|No|

An example message looks like the following:

`0xFF010000010F010AB23F`

In a hypothetical first person shooter game implementing GGMP, this would be interpreted as follows:

* BEGIN GGMP MESSAGE ID 0x0000010F FROM CLIENT 0x01
* Actor 01 (Player 1)
* Takes Action 0A (Picks up weapon)
* Under Condition B2 (an AK-47)
* Under Condition 3F (From location defined by 3F)
* END GGMP MESSAGE

Note that any item in parentheses is implementation specific. GGMP only defines Message Components and their size and location. Their use is left to the implementor. 

However, this RFC does mandate the following requirements for GGMP:

* The game server MUST be known as Client ID 0x00. In peer-to-peer implementations, the peer hosting the game server MUST be known as Client ID 0x00.
* If an implementation makes use of Message IDs, the combination of Message ID and Client ID MUST be unique across every message sent by that client. _(What should happen in case of overflow?)_

Additionally, this RFC makes the following suggestions about implementations of GGMP:

* Implementors requiring only one Condition on an Action SHOULD use Condition 1, not Condition 2
* Implementors requiring additional Conditions or data SHOULD denote a range of Actions as requiring a second message, and program their servers and clients accordingly.
* Actor 00 SHOULD refer to the game server (or otherwise the keeper of the game state). 
* GGMP SHOULD be used for game state-related events only. For other game-related networking needs, such as the transfer of game assets, another protocol should be used.

## Message Component Details

### Header
**REQUIRED**
The Header MUST be set to 0xFF

### Client ID
**REQUIRED**
The Client ID MUST correspond to exactly one (1) connected game client. The protocol specification makes no suggestion as to how this assignment should be implemented. However, a game client SHOULD NOT send GGMP messages until it has been assigned and received a Client ID. 

### Message ID
**OPTIONAL**
The Message ID is assigned by the game client. Game clients MUST keep track of their own Message IDs. Message IDs MUST begin at 0x00000000. Message IDs MUST be incremented by one (1) every time a game client sends a Message. The use of Message IDs is OPTIONAL. If Message IDs are not used by an implementation, they MUST be set to 0x00000000 for every Message sent.

### Actor ID, Action ID
**REQUIRED**
Actors and Actions are defined by the game's implementation.

### Action Condition 1, Action Condition 2
**OPTIONAL**
Action Conditions specify parameters under which Actions are taken. Their use is optional. If a Message does not include an Action Condition, both Conditions MUST be set to 0x00. If an Action requires only one (1) Condition, the Message SHOULD use Condition 1. 



## Message Component Motivations 

### Header
The header allows for a simple way to confirm that a stream of 10 bytes is a valid GGMP Message. Additionally, the header may be extended in the future to allow for differing message types.

### Client ID
The Client ID provides a mechanism for making GGMP messages as self-contained as possible. Without it, a game server would have to provide its own mapping of client to IP address, a potentially expensive operation.

### Message ID
This OPTIONAL component allows server and client programmers a wide range of utility. Message IDs can be used to estimate packet loss, ensure correct ordering of actions, and so on.

### Actor, Action, and Conditions  
These components comprise the core architecture of GGMP. Because many game servers and engines use an event-based design pattern, sending actions (as opposed to something like sending states) appears to be a natural fit for such a design.

## Comments
1. **Cameron Clausen** - 6 September 2015 - "TCP is a lot slower than UDP. UDP is kinda the default for gaming stuff. Your nongoal should probably be a goal. Esp if you use UDP. You're essentially saying you're fine if the protocol breaks because someone glitches their internet to not send out-of-ammo messages. 8 bytes seems like a lot now (and may be for the scope of your current game) but extensibility or the ability to designate extra payload would be helpful."

2. **Bret Mattingly** - 9 September 2015 - "A client ID and message ID component could further extend the usability of the protocol."