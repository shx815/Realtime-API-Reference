## input_audio_buffer.committed

Returned when an input audio buffer is committed, either by the client or automatically in server VAD mode. The item_id property is the ID of the user message item that will be created, thus a conversation.item.created event will also be sent to the client.

- **event_id** (string): The unique ID of the server event.
- **item_id** (string): The ID of the user message item that will be created.
previous_item_id
- **previous_item_id** (string): The ID of the preceding item after which the new item will be inserted. Can be null if the item has no predecessor.
- **type** (string): The event type, must be input_audio_buffer.committed.


### OBJECT input_audio_buffer.committed
```json
{
    "event_id": "event_1121",
    "type": "input_audio_buffer.committed",
    "previous_item_id": "msg_001",
    "item_id": "msg_002"
}
```