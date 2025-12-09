## response.mcp_call.in_progress

Returned when an MCP tool call has started and is in progress.

- **event_id** (string): The unique ID of the server event.

- **item_id** (string): The ID of the MCP tool call item.

- **output_index** (integer): The index of the output item in the response.

- **type** (string): The event type, must be response.mcp_call.in_progress.


### OBJECT response.mcp_call.in_progress
```json
{
    "event_id": "event_6301",
    "type": "response.mcp_call.in_progress",
    "output_index": 0,
    "item_id": "mcp_call_001"
}
```