## conversation.item.truncated

Returned when an earlier assistant audio message item is truncated by the client with a conversation.item.truncate event. This event is used to synchronize the server's understanding of the audio with the client's playback.

This action will truncate the audio and remove the server-side text transcript to ensure there is no text in the context that hasn't been heard by the user.

- **audio_end_ms** (integer): The duration up to which the audio was truncated, in milliseconds.
- **content_index** (integer): The index of the content part that was truncated.
- **event_id** (string): The unique ID of the server event.
- **item_id** (string): The ID of the assistant message item that was truncated.
- **type** (string): The event type, must be conversation.item.truncated.


### OBJECT conversation.item.truncated
```json
{
    "event_id": "event_2526",
    "type": "conversation.item.truncated",
    "item_id": "msg_004",
    "content_index": 0,
    "audio_end_ms": 1500
}
```