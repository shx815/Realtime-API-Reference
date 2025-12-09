## response.content_part.added

Returned when a new content part is added to an assistant message item during response generation.

- **content_index** (integer): The index of the content part in the item's content array.

- **event_id** (string): The unique ID of the server event.

- **item_id** (string): The ID of the item to which the content part was added.

- **output_index** (integer): The index of the output item in the response.

- **part** (object): The content part that was added.
    - **audio** (string): Base64-encoded audio data (if type is "audio").
    - **text** (string): The text content (if type is "text").
    - **transcript** (string): The transcript of the audio (if type is "audio").
    - **type** (string): The content type ("text", "audio").

- **response_id** (string): The ID of the response.

- **type** (string): The event type, must be response.content_part.added.


### OBJECT response.content_part.added
```json
{
    "event_id": "event_3738",
    "type": "response.content_part.added",
    "response_id": "resp_001",
    "item_id": "msg_007",
    "output_index": 0,
    "content_index": 0,
    "part": {
        "type": "text",
        "text": ""
    }
}
```