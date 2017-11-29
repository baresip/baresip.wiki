This is a *discussion* page for discussing the new MQTT event module. Currently (Nov 29 2017) it's in a development branch called "mqtt_module". In this discussion we separate events emitted by baresip from
API actions (request/response). This document focuses on the events.

# Identifiers

Events are identified by
* SIP Account
* SIP Call-ID header value

Not all events have a Call-ID.

# Event types

All events have a "type" field

Currently the uag_event_str from ua.c is used:

* `        case UA_EVENT_REGISTERING:          return "REGISTERING";`
*         `case UA_EVENT_REGISTER_OK:          return "REGISTER_OK";`
*         `case UA_EVENT_REGISTER_FAIL:        return "REGISTER_FAIL";`
*         `case UA_EVENT_UNREGISTERING:        return "UNREGISTERING";`
*         `case UA_EVENT_SHUTDOWN:             return "SHUTDOWN";`
*         `case UA_EVENT_EXIT:                 return "EXIT";`
*         `case UA_EVENT_CALL_INCOMING:        return "CALL_INCOMING";`
*         `case UA_EVENT_CALL_RINGING:         return "CALL_RINGING";`
*         `case UA_EVENT_CALL_PROGRESS:        return "CALL_PROGRESS";`
*         `case UA_EVENT_CALL_ESTABLISHED:     return "CALL_ESTABLISHED";`
*         `case UA_EVENT_CALL_CLOSED:          return "CALL_CLOSED";`
*         `case UA_EVENT_CALL_TRANSFER_FAILED: return "TRANSFER_FAILED";`
*         `case UA_EVENT_CALL_DTMF_START:      return "CALL_DTMF_START";`
*         `case UA_EVENT_CALL_DTMF_END:        return "CALL_DTMF_END";`



# Format

Currently the format for a message is simple. AOR and event in a string separated by a comma.

`sip:aeh@iptel.org,CALL_ESTABLISHED`

We would like to suggest a JSON format instead. Example:

` {`
    `type : "CALL_ESTABLISHED",`
    `accountaor : "sip:alice@biloxi.example.com",`
    `direction: "incoming",`
    `peeraor: "sip:bob@sollentuna.example.com"`
 `}`

The type and accountaor exists today. If possible, some metadata about the event can be
added, like the above "direction" and "peeraor". This may be added in the future.

# Topics

Topics should be configurable. For events, the should be an option to send events
on a specific channel per type. This is to be able to have filtering
in subscriptions of events on the monitoring system (the consumer of the MQTT messages).

## Event Base topic

The base topic for events should be configurable. If no other topic-related configuration
options are available, this is the topic used for publishing events.

`mqtteventbasetopic = "/baresip/events"`


## Event type for topic

`mqtteventaddtype = yes | no`

If enabled, the event type in lower case is added to the topic

`/baresip/events/call_incoming`

will be the topic for incoming calls.