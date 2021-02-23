
This page is created for the CORTX Open Source community. This page provides information for all the upcoming trainings. 
The CORTX-Community can join the upcoming training using the provided invite or view the recordings of previously recorded sessions.

|Session   |Date   |Training Agenda  |Presenter    |Invite    |Presentation Link    |Recording Link    |Prep Material       |
|----------|-------|-----------------|-------------|----------|---------------------|------------------|--------------------|
|          |       |                 |             |          |                     |                  |CORTX Training      |
|01        |04-Feb-2021 |**Motr Libraries** |Nikita    |          |Presentation         |Recording         |Motr libraris source code/headers|
|          |       |            |             |          |                     |                  |                    |
|02        |09-Feb-2021 |**DTM Design** |Anatoliy      |          |Presentation         |Recording         |                    |
|          |       |Metadata DTM     |             |          |                     |                  |                    |
|          |       |Data DTM         |             |          |                     |                  |                    |
|          |       |Performance implication|             |          |                     |                  |                    |
|          |       |Using special hardware to speed-up performance|          |        |                     |            |            |
|          |       |            |             |          |                     |                  |                    |
|03        |11-Feb-2021  |NA         |NA           |NA        |NA       |NA      |Session cancelled due unavailability of the presenter|
|          |       |            |             |          |                     |                  |                    |
|04        |16-Feb-2021  |**State machines, ASTs, and localities** |Nikita | |Presentation  |Recording  | |
|          |       |            |             |          |                     |                  |                    |
|05        |18-Feb-2021  |**RPC and FOPs** |Madhav    |           |Presentation         |Recording         |                    |
|          |       |Coalescing of RPC request|             |          |                     |                  |                    |
|          |       |Possible improvements|             |          |                     |                  |                    |
|          |       |Timeout and error handling|             |          |                     |                  |                    |
|          |       |Deadlock detection|             |          |                     |                  |                    |
|          |       |xcode| Nikita |             |          |                     |                  |                    |
|          |       |            |             |          |                     |                  |                    |
|06        |23-Feb-2021  |**Request handler, FOM** |Madhav, Nikita  | [Invite](https://seagate.webex.com/seagate/j.php?MTID=m9772560f9d2e9419dce7f9f5eff89645)| | |  | LNet, m0net, RPC, REQH flow training by Anatoliy|
|          |       |Queuing of IOs in motr?|             |          |                     |                  |                    |
|          |       |Adding support to stop processing new IOs and keep adding them to queue. (queue non-volatile?)|    | |     ||   |
|          |       |Types of FOM |             |          |                     |                  |                    |
|          |       |1. Read FOM  |             |          |                     |                  |                    |
|          |       |2. Write FOM |             |          |                     |                  |                    |
|          |       |3. CAS FOM etc |             |          |                     |                  |                    |
|          |       |FOM Scheduling and AST |             |          |                     |                  |                    |
|          |       |Advantages and disadvantages of AST| Nikita    |       |     |                 |                    |
|          |       |Possible design alternatives to AST| Nikita    |       |     |                  |                   |
|          |       |            |             |          |                     |                  |                    |
|07        |?      |**Layouts and Pool Versions** |Nikita  |           |         |         |                    |
|          |       | Formulaic Pool Versions Details  |          |          |                |              |                    |
|          |       | Switching Policy |             |          |                     |                  |                    |
|          |       | Write object flow end-to-end |             |          |                     |                  |                    |
|          |       |    Code flow and important data structure |             |          |            |              |                    |
|          |       | Read object flow end-to-end |             |          |                     |                  |                    |
|          |       |    Code flow and important data structure |             |          |            |              |                    |
|          |       |            |             |          |                     |                  |                    |
|08        |?      |**Metadata operation flow for following use case** |Nikita  |           |         |         |                    |
|          |       | Reads (lookup)  |          |          |                |              |                    |
|          |       | Write (lookup and update) |             |          |                     |                  |                    |
|          |       | DIX Put |             |          |                     |                  |                    |
|          |       | DIX Get |             |          |            |              |                    |
|          |       | DIX Delete |             |          |                     |                  |                    |
|          |       |            |             |          |                     |                  |                    |
|09        |25-Feb-2021  |  **Transaction** |Anatoliy     |          |            |              |                    |
|          |       | Write Log Ahead, FOL conceptual view  |          |          |                |              |                    |
|          |       | Logging Structure |             |          |                     |                  |                    |
|          |       | Group and its impact on performance |             |          |              |             |                    |
|          |       | Stob IO performance for transactions and how it can be speed up |             |          |            |              |                    |
|          |       | Use of SSDs for metadata |             |          |                     |                  |                    |
|          |       | Credit Calculations |             |          |                     |                  |                    |
|          |       |            |             |          |                     |                  |                    |
|10        |02-Mar-2021  |  **Resource Manager** |Nikita     |          |            |              |                    |
|          |       | RM Selection if current one goes down  |          |          |                |              |                    |
|          |       | Use case for read and write |             |          |                     |                  |                    |
|          |       | Resource Locking and failure handling |             |          |              |             |                    |
|          |       |            |             |          |                     |                  |                    |
|11        |04-Mar-2021  |  **Confd** |Nikita     |          |            |              |                    |
|          |       | Topology and its mapping with motr data structure  |          |          |            |            |                |
|          |       | How the data structure gets update with HA events |           |          |            |            |                |
|          |       | Types of external Hare Event Motr process |             |          |              |             |                    |
|          |       |            |             |          |                     |                  |                    |
|12        |09-Mar-2021  |  **Motr Client (Clovis) and its functionality** |Madhav   |          |            |              |                 |
|          |       |            |             |          |                     |                  |                    |
|13        |11-Mar-2021  |  **B-Tree in Motr** |Nikita     |          |            |              |                    |
|          |       | Current structure  |          |          |            |            |                |
|          |       | Typical B-Tree node addition, removal and its add operation to transaction |           |          |            |            |                |
|          |       | Basic B-Tree operation standard can we separate them from motr action and database |             |          |              |             |                    |
|          |       | Can we get rid of volatile files from node? will help in Swap Space Task  |          |          |            |            |                |
|          |       | Credit calculations |           |          |            |            |                |
|          |       | New B-Tree Design |             |          |              |             |                    |
|          |       |            |             |          |                     |                  |                    |
|14        |16-Mar-2021  |  **Balloc** |Huanghua, Shashank   |          |            |              |                    |
|          |       | Current Algo  |          |          |            |            |                |
|          |       | Possible new algo and limitations |           |          |            |            |                |
|          |       | Best choice for our workload |             |          |              |             |                    |
|          |       |            |             |          |                     |                  |                    |
|15        |18-Mar-2021  |         |          |          |            |              |                    |
|          |       |            |             |          |                     |                  |                    |
|16        |23-Mar-2021  |  **SNS Repair**  |Nikita   |          |            |              |                    |
|          |       | Current Design  |          |          |            |            |                |
|          |       | Data Rebalance |           |          |            |            |                |
|          |       | Metadata Rebalance |             |          |              |             |                    |
|          |       | Sliding Window Protocol advantage/disadvantage  |          |          |            |            |                |
|          |       |            |             |          |                     |                  |                    |
|17        |       |  **Parity declustering** |Nikita   |          |            |              |                    |
|          |       |            |             |          |                     |                  |                    |
|18        |       |  **Debugging tools and techniques** |Anatoliy   |          |            |              |                    |
|          |       |           |          |          |            |            | Hua has link to recording for debugging dix related issue by Anatoliy  |

