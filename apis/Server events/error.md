# Server events

These are events emitted from the OpenAI Realtime WebSocket server to the client.

## error

Returned when an error occurs, which could be a client problem or a server problem. Most errors are recoverable and the session will stay open, we recommend to implementors to monitor and log error messages by default.

- **error** (object): Details of the error.
  
  - **message** (string): A human-readable error message.
  
  - **type** (string): The type of error (e.g., `"invalid_request_error"`, `"server_error"`).
  
  - **code** (string): Error code, if any.
  
  - **event_id** (string): The event_id of the client event that caused the error, if applicable.
  
  - **param** (string): Parameter related to the error, if any.

- **event_id** (string): The unique ID of the server event.

- **type** (string): The event type, must be `error`.

### OBJECT error
```json
{
    "event_id": "event_890",
    "type": "error",
    "error": {
        "type": "invalid_request_error",
        "code": "invalid_event",
        "message": "The 'type' field is missing.",
        "param": null,
        "event_id": "event_567"
    }
}
```