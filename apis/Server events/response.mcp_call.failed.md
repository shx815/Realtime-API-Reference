## response.mcp_call.failed

Returned when an MCP tool call has failed.

- **event_id** (string): The unique ID of the server event.

- **item_id** (string): The ID of the MCP tool call item.

- **output_index** (integer): The index of the output item in the response.

- **type** (string): The event type, must be response.mcp_call.failed.


### OBJECT response.mcp_call.failed
```json
{
    "event_id": "event_6303",
    "type": "response.mcp_call.failed",
    "output_index": 0,
    "item_id": "mcp_call_001"
}
```