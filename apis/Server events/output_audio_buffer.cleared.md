## output_audio_buffer.cleared

WebRTC/SIP Only: Emitted when the output audio buffer is cleared. This happens either in VAD mode when the user has interrupted (input_audio_buffer.speech_started), or when the client has emitted the output_audio_buffer.clear event to manually cut off the current audio response. 

- **event_id** (string): The unique ID of the server event.
- **response_id** (string): The unique ID of the response that produced the audio.
- **type** (string): The event type, must be output_audio_buffer.cleared.

### OBJECT output_audio_buffer.cleared
```json
{
    "event_id": "event_abc123",
    "type": "output_audio_buffer.cleared",
    "response_id": "resp_abc123"
}
```