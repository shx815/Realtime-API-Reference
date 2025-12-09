## response.output_audio_transcript.done

Returned when the model-generated transcription of audio output is done streaming. Also emitted when a Response is interrupted, incomplete, or cancelled.

- **content_index** (integer): The index of the content part in the item's content array.

- **event_id** (string): The unique ID of the server event.

- **item_id** (string): The ID of the item.

- **output_index** (integer): The index of the output item in the response.

- **response_id** (string): The ID of the response.

- **type** (string): The event type, must be response.output_audio_transcript.done.


### OBJECT response.output_audio_transcript.done
```json
{
    "event_id": "event_4748",
    "type": "response.output_audio_transcript.done",
    "response_id": "resp_001",
    "item_id": "msg_008",
    "output_index": 0,
    "content_index": 0,
    "transcript": "Hello, how can I assist you today?"
}
```