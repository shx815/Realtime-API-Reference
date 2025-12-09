## output_audio_buffer.stopped

WebRTC/SIP Only: Emitted when the output audio buffer has been completely drained on the server, and no more audio is forthcoming. This event is emitted after the full response data has been sent to the client (response.done). Learn more.

- **event_id** (string): The unique ID of the server event.
- **response_id** (string): The unique ID of the response that produced the audio.
- **type** (string): The event type, must be output_audio_buffer.stopped.

### OBJECT output_audio_buffer.stopped
```json
{
    "event_id": "event_abc123",
    "type": "output_audio_buffer.stopped",
    "response_id": "resp_abc123"
}
```