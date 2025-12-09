## response.output_text.done

Returned when the text value of an "output_text" content part is done streaming. Also emitted when a Response is interrupted, incomplete, or cancelled.

- **content_index** (integer): The index of the content part in the item's content array.

- **delta** (string): The text delta.

- **event_id** (string): The unique ID of the server event.

- **item_id** (string): The ID of the item to which the content part was added.

- **output_index** (integer): The index of the output item in the response.

- **response_id** (string): The ID of the response.

- **text** (string): The final text content.

- **type** (string): The event type, must be response.output_text.done.


### OBJECT response.output_text.done
```json
{
    "event_id": "event_4344",
    "type": "response.output_text.done",
    "response_id": "resp_001",
    "item_id": "msg_007",
    "output_index": 0,
    "content_index": 0,
    "text": "Sure, I can help with that."
}
```