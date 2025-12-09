## rate_limits.updated

Emitted at the beginning of a Response to indicate the updated rate limits. When a Response is created some tokens will be "reserved" for the output tokens, the rate limits shown here reflect that reservation, which is then adjusted accordingly once the Response is completed.

- **event_id** (string): The unique ID of the server event.

- **rate_limits** (array): List of rate limit information.

    - **limit** (integer): The maximum allowed value for the rate limit.

    - **name** (string): The name of the rate limit (requests, tokens).

    - **remaining** (integer): The remaining value before the limit is reached.

    - **reset_seconds** (number): Seconds until the rate limit resets.

- **type** (string): The event type, must be rate_limits.updated.

### OBJECT rate_limits.updated
```json
{
    "event_id": "event_5758",
    "type": "rate_limits.updated",
    "rate_limits": [
        {
            "name": "requests",
            "limit": 1000,
            "remaining": 999,
            "reset_seconds": 60
        },
        {
            "name": "tokens",
            "limit": 50000,
            "remaining": 49950,
            "reset_seconds": 60
        }
    ]
}
```