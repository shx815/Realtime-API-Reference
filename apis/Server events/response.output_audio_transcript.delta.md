## response.output_audio_transcript.delta

Returned when the model-generated transcription of audio output is updated.

- **content_index** (integer): The index of the content part in the item's content array.

- **delta** (string): The text delta.

- **event_id** (string): The unique ID of the server event.

- **item_id** (string): The ID of the item.

- **output_index** (integer): The index of the output item in the response.

- **response_id** (string): The ID of the response.

- **type** (string): The event type, must be response.output_audio_transcript.delta.


### OBJECT response.output_audio_transcript.delta
```json
{
    "event_id": "event_4546",
    "type": "response.output_audio_transcript.delta",
    "response_id": "resp_001",
    "item_id": "msg_008",
    "output_index": 0,
    "content_index": 0,
    "delta": "Hello, how can I a"
}
```