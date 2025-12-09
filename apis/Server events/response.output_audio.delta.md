## response.output_audio.delta

Returned when the model-generated audio is updated.

- **content_index** (integer): The index of the content part in the item's content array.

- **delta** (string): Base64-encoded audio data delta.

- **event_id** (string): The unique ID of the server event.

- **item_id** (string): The ID of the item.

- **output_index** (integer): The index of the output item in the response.

- **response_id** (string): The ID of the response.

- **type** (string): The event type, must be response.output_audio.delta.


### OBJECT response.output_audio.delta
```json
{
    "event_id": "event_4950",
    "type": "response.output_audio.delta",
    "response_id": "resp_001",
    "item_id": "msg_008",
    "output_index": 0,
    "content_index": 0,
    "delta": "Base64EncodedAudioDelta"
}
```