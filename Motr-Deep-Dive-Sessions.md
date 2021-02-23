# Motr Deep Dive Session

This page is created for the CORTX Open Source community. This page provides information for all the upcoming trainings, CORTX-Community can join the upcoming training using the provided invite or view the recordings of previously recorded sessions.

|Session   |Date   |Training Agenda  |Presenter    |Invite    |Presentation Link    |Recording Link    |Prep Material       |
|----------|-------|-----------------|-------------|----------|---------------------|------------------|--------------------|
|          |       |                 |             |          |                     |                  |CORTX Training      |
|01        |04-Feb-2021 |Motr Libraries |Nikita    |          |Presentation         |Recording         |Motr libraris source code/headers|
|02        |09-Feb-2021 |DTM Design |Anatoliy      |          |Presentation         |Recording         |                    |
|          |       |Metadata DTM     |             |          |                     |                  |                    |
|          |       |Data DTM         |             |          |                     |                  |                    |
|          |       |Performance implication|             |          |                     |                  |                    |
|          |       |Using special hardware to speed-up performance|          |        |                     |            |            |
|03        |11-Feb-2021  |NA         |NA           |NA        |NA       |NA      |Session cancelled due unavailability of the presenter|
|04        |16-Feb-2021  |State machines, ASTs, and localities |Nikita | |Presentation  |Recording  | |
|05        |18-Feb-2021  |RPC and FOPs |Madhav    |           |Presentation         |Recording         |                    |
|          |       |Coalescing of RPC request|             |          |                     |                  |                    |
|          |       |Possible improvements|             |          |                     |                  |                    |
|          |       |Timeout and error handling|             |          |                     |                  |                    |
|          |       |Deadlock detection|             |          |                     |                  |                    |
|          |       |xcode| Nikita |             |          |                     |                  |                    |
|06        |23-Feb-2021  |Request handler, FOM |Madhav, Nikita  | [Invite](https://seagate.webex.com/seagate/j.php?MTID=m9772560f9d2e9419dce7f9f5eff89645)| | |  | LNet, m0net, RPC, REQH flow training by Anatoliy|
||            |Queuing of IOs in motr?|    | | |     ||
||            |Adding support to stop processing new IOs and keep adding them to queue. (queue non-volatile?)|    | |     ||   |
||            |Types of FOM| |   | |     ||
||            |1. Read FOM|   | | |     ||
||            |2. Write FOM|   | | |     ||
||            |3. CAS FOM etc|  |  | |     ||
||            |FOM Scheduling and AST|    | |     |||
||            |Advantages and disadvantages of AST| Nikita    | |   |  ||
||            |Possible design alternatives to AST| Nikita  | |  |   ||
