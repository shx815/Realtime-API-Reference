## response.output_audio.done

Returned when the model-generated audio is done. Also emitted when a Response is interrupted, incomplete, or cancelled.

- **content_index** (integer): The index of the content part in the item's content array.

- **event_id** (string): The unique ID of the server event.

- **item_id** (string): The ID of the item.

- **output_index** (integer): The index of the output item in the response.

- **response_id** (string): The ID of the response.

- **type** (string): The event type, must be response.output_audio.done.


### OBJECT response.output_audio.done
```json
{
    "event_id": "event_5152",
    "type": "response.output_audio.done",
    "response_id": "resp_001",
    "item_id": "msg_008",
    "output_index": 0,
    "content_index": 0
}
```