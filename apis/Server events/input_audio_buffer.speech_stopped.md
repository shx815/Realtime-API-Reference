## input_audio_buffer.speech_stopped

Returned in server_vad mode when the server detects the end of speech in the audio buffer. The server will also send an conversation.item.created event with the user message item that is created from the audio buffer.

- **audio_end_ms** (integer): Milliseconds since the session started when speech stopped. This will correspond to the end of audio sent to the model, and thus includes the min_silence_duration_ms configured in the Session.
- **event_id** (string): The unique ID of the server event.
- **item_id** (string): The ID of the user message item that will be created.
- **type** (string): The event type, must be input_audio_buffer.speech_stopped.

### OBJECT input_audio_buffer.speech_stopped
```json
{
    "event_id": "event_1718",
    "type": "input_audio_buffer.speech_stopped",
    "audio_end_ms": 2000,
    "item_id": "msg_003"
}
```