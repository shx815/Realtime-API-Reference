## input_audio_buffer.clear

Send this event to clear the audio bytes in the buffer. The server will respond with an input_audio_buffer.cleared event.

- **event_id** (string): Optional client-generated ID used to identify this event.
- **type** (string): The event type, must be `input_audio_buffer.clear`.


### OBJECT input_audio_buffer.clear

```json
{
    "event_id": "event_012",
    "type": "input_audio_buffer.clear"
}
```