## conversation.item.retrieve

Send this event when you want to retrieve the server's representation of a specific item in the conversation history. This is useful, for example, to inspect user audio after noise cancellation and VAD. The server will respond with a conversation.item.retrieved event, unless the item does not exist in the conversation history, in which case the server will respond with an error.

- **event_id** (string): Optional client-generated ID used to identify this event.
- **item_id** (string): The ID of the item to retrieve.
- **type** (string): The event type, must be `conversation.item.retrieve`.

### OBJECT input_audio_buffer.commit

```json
{
    "event_id": "event_901",
    "type": "conversation.item.retrieve",
    "item_id": "item_003"
}
```