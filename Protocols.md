## Protocols

Telepathy API consists of 2 protocols. 
* Command Protocol
* Heartbeat Protocol

### Command Protocol
Command protocol is used for both manual and automate control.

#### Format
```
| _ _  | _ _ | _ _ _ _ |
| TYPE | ID  | COMMAND |
```

##### TYPES
Specify types of the packet. We need to separate types of manual and automate control.  
This allows dispatcher to direct command to proper handler correctly.
```
REQ_M_TYPE : 00 (Request type for manual control.)
ACK_M_TYPE : 01 (Acknowledge type for manual control.)
REQ_A_TYPE : 10 (Request type for automate control.)
ACK_A_TYPE : 11 (Acknowledge type for automate control.)
```

##### IDS
Each packet contains unique IDs. These IDs are reused once ACK packet for that ID is received.
```
ID_0 : 00
ID_1 : 01
ID_2 : 10
ID_3 : 11
```
##### COMMANDS
There are total of 8 commands used in manual mode.
```
COMMAND_NONE        0000
COMMAND_UP          0001
COMMAND_UPRIGHT     0010
COMMAND_RIGHT       0011
COMMAND_DOWNRIGHT   0100
COMMAND_DOWN        0101
COMMAND_DOWNLEFT    0110
COMMAND_LEFT        0111
COMMAND_UPLEFT      1000
```

### HeartBeat Protocol
Command protocol is used in automate mode to serve 2 purposes.  
One is to check if robot is still running. Second is to check for task status (OK/ERR).


#### Format
```
| _ _  | _ _ | _ _ _ _ |
| TYPE | NOT USED      |
```

##### TYPES
```
HEART_REQ  0000
HEART_ACK  0100
HEART_DONE 1000
HEART_ERR  1100
```
