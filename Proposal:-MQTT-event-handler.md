This is a *discussion* page for discussing the new MQTT event module. Currently (Nov 29 2017) it's in a development branch called "mqtt_module".

#Identifiers
Events are identified by
* SIP Account
* SIP Call-ID header value

Not all events have a Call-ID.

#Event types
All events have a "type" field

Currently the uag_event_str from ua.c is used:

`        case UA_EVENT_REGISTERING:          return "REGISTERING";`
        `case UA_EVENT_REGISTER_OK:          return "REGISTER_OK";`
        `case UA_EVENT_REGISTER_FAIL:        return "REGISTER_FAIL";`
        `case UA_EVENT_UNREGISTERING:        return "UNREGISTERING";`
        `case UA_EVENT_SHUTDOWN:             return "SHUTDOWN";`
        `case UA_EVENT_EXIT:                 return "EXIT";`
        `case UA_EVENT_CALL_INCOMING:        return "CALL_INCOMING";`
        `case UA_EVENT_CALL_RINGING:         return "CALL_RINGING";`
        `case UA_EVENT_CALL_PROGRESS:        return "CALL_PROGRESS";`
        `case UA_EVENT_CALL_ESTABLISHED:     return "CALL_ESTABLISHED";`
        `case UA_EVENT_CALL_CLOSED:          return "CALL_CLOSED";`
        `case UA_EVENT_CALL_TRANSFER_FAILED: return "TRANSFER_FAILED";`
        `case UA_EVENT_CALL_DTMF_START:      return "CALL_DTMF_START";`
        `case UA_EVENT_CALL_DTMF_END:        return "CALL_DTMF_END";`


