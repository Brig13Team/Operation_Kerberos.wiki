## Eventsystem

#### dorb_events_fnc_addEventHandler
    Parameter(s):
        0 : STRING - Name of the Eventhandler
        1 : STRING/CODE - the code of the Eventhandler
    (optional)
        2 : MISSIONNAMESPACE(default)/UINAMESPACE/PARSINGNAMESPACE/OBJECT/GROUP/TASK/LOCATION - Place to save the Eventhandler
    Returns:
        SCALAR - ID of the Eventhandler

#### dorb_events_fnc_removeEventHandler
    Parameter(s):
        0 : STRING - Name of the Eventhandler
        1 : ID - the ID of the Eventhandler
    (optional)
        2 : MISSIONNAMESPACE(default)/UINAMESPACE/PARSINGNAMESPACE/OBJECT/GROUP/TASK/LOCATION - Place to save the Eventhandler
    Returns:
        SCALAR - ID of the Eventhandler

#### dorb_events_fnc_removeAllEventHandler
    Parameter(s):
    (optional)
        0 : MISSIONNAMESPACE(default)/UINAMESPACE/PARSINGNAMESPACE/OBJECT/GROUP/TASK/LOCATION - Place to save the Eventhandler
        1 : STRING - Name of the Eventhandler - if not set, all Eventhandler will be removed

#### dorb_events_fnc_LocalEvent
    Parameter(s):
        0 : STRING - Name of the Eventhandler
        1 : ARRAY - Parameter for the Event
    (optional)
        2 : MISSIONNAMESPACE(default)/UINAMESPACE/PARSINGNAMESPACE/OBJECT/GROUP/TASK/LOCATION - Place to save the Eventhandler
    Returns:
        BOOL - Eventhandler was executed

#### dorb_events_fnc_serverEvent
    Parameter(s):
        0 : STRING - Name of the Eventhandler
        1 : ARRAY - Parameter for the Event
    (optional)
        2 : MISSIONNAMESPACE(default)/UINAMESPACE/PARSINGNAMESPACE/OBJECT/GROUP/TASK/LOCATION - Place to save the Eventhandler

#### dorb_events_fnc_globalEvent
    Parameter(s):
        0 : STRING - Name of the Eventhandler
        1 : ARRAY - Parameter for the Event
    (optional)
        2 : MISSIONNAMESPACE(default)/UINAMESPACE/PARSINGNAMESPACE/OBJECT/GROUP/TASK/LOCATION - Place to save the Eventhandler


***


#### dorb_events_fnc_globalExec
    Description:
        spawns a function global
        Target can be (-5 == AllPlayer)||(-4 == Headless,Server)||(-3 == Headless)||(-2 == global)||(-1 == AllClients)||(0 == server)
    Parameter(s):
        0 : CODE/STRING - code/function to be executed
        (optional)
        1 : ANY - Parameter
        2 : SCALAR - Target
        3 : BOOLEAN - execute on this machine too (default true)
    Returns:
        BOOL - if executed

#### dorb_events_fnc_targetExec
    Description:
        spawns a function where a abject is local
        less network traffic then EventExecLocal

    Parameter(s):
        0 : OBJECT
        1 : CODE/STRING
        2 : ANY - Parameter

#### dorb_events_fnc_targetExecFast
    Description:
        spawns a function if a object is local
        faster then EventLocal, but more networktraffic for all clients

    Parameter(s):
        0 : OBJECT
        1 : CODE/STRING
        2 : ANY - Parameter