## output_audio_buffer.started

WebRTC/SIP Only: Emitted when the server begins streaming audio to the client. This event is emitted after an audio content part has been added (response.content_part.added) to the response. Learn more.

- **event_id** (string): The unique ID of the server event.
- **response_id** (string): The unique ID of the response that produced the audio.
- **type** (string): The event type, must be output_audio_buffer.started.

### OBJECT output_audio_buffer.started
```json
{
    "event_id": "event_abc123",
    "type": "output_audio_buffer.started",
    "response_id": "resp_abc123"
}
```