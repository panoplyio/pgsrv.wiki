@startuml

skinparam style strictuml

state ReadyForQuery: Session opened

state ReadyForQuery: Saved statements (named/unnamed)

state ReadyForQuery: No portals

state Parsed : Statement created

state Parsed : Waiting for sync or additional steps

state Planned : Portal created

state Planned : Waiting for sync or additional steps

state Execution

state Execution : Waiting for sync or additional steps

[*] --> ReadyForQuery : connect

ReadyForQuery --> ReadyForQuery : Query (**Q**)

ReadyForQuery --> Parsed : Parse (**P**)\nDescribe (**D**)

ReadyForQuery --> Planned : Bind (**B**)\n(named stmt)

Parsed --> Planned : Bind (**B**)

Parsed --> ReadyForQuery : Query (**Q**)\nSync (**S**)

Parsed --> Parsed : Parse (**P**)\nDescribe (**D**)

Planned --> Execution : Execute (**E**)

Planned --> Planned : Bind (**B**)\nDescribe (**D**)

Planned --> ReadyForQuery : Query (**Q**)\nSync (**S**)

Planned --> Parsed : Parse (**P**)

Execution --> Execution : Execute (**E**)

Execution --> ReadyForQuery : All rows sent\nSync (**S**)\nQuery (**Q**)\nFlush (**H**)

ReadyForQuery --> [*] : disconnect

footer

***Errors in each state do not revert the state to the previous state but only cancels progress to the next state**

end footer

@enduml