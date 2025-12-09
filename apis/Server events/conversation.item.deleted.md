## conversation.item.deleted

Returned when an item in the conversation is deleted by the client with a conversation.item.delete event. This event is used to synchronize the server's understanding of the conversation history with the client's view.

- **event_id** (string): The unique ID of the server event.
- **item_id** (string): The ID of the item that was deleted.
- **type** (string): The event type, must be conversation.item.deleted.


### OBJECT conversation.item.deleted
```json
{
    "event_id": "event_2728",
    "type": "conversation.item.deleted",
    "item_id": "msg_005"
}
```