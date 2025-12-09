## response.output_text.delta

Returned when the text value of an "output_text" content part is updated.

- **content_index** (integer): The index of the content part in the item's content array.

- **delta** (string): The text delta.

- **event_id** (string): The unique ID of the server event.

- **item_id** (string): The ID of the item to which the content part was added.

- **output_index** (integer): The index of the output item in the response.

- **response_id** (string): The ID of the response.

- **type** (string): The event type, must be response.output_text.delta.


### OBJECT response.output_text.delta
```json
{
    "event_id": "event_4142",
    "type": "response.output_text.delta",
    "response_id": "resp_001",
    "item_id": "msg_007",
    "output_index": 0,
    "content_index": 0,
    "delta": "Sure, I can h"
}
```