## input_audio_buffer.dtmf_event_received

SIP Only: Returned when an DTMF event is received. A DTMF event is a message that represents a telephone keypad press (0–9, *, #, A–D). The event property is the keypad that the user press. The received_at is the UTC Unix Timestamp that the server received the event.

- **event** (string): The telephone keypad that was pressed by the user.
- **received_at** (integer): UTC Unix Timestamp when DTMF Event was received by server.
- **type** (string): The event type, must be input_audio_buffer.dtmf_event_received.


### OBJECT input_audio_buffer.dtmf_event_received
```json
{
    "type":" input_audio_buffer.dtmf_event_received",
    "event": "9",
    "received_at": 1763605109,
}
```