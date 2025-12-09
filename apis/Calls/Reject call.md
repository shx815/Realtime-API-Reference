## Reject call

`POST https://api.openai.com/v1/realtime/calls/{call_id}/reject`

Decline an incoming SIP call by returning a SIP status code to the caller.

### Path parameters

- **call_id** (string, required): The identifier for the call provided in the `realtime.call.incoming` webhook.

### Request body

- **status_code** (integer, optional): SIP response code to send back to the caller. Defaults to 603 (Decline) when omitted.

### Returns

Returns 200 OK after OpenAI sends the SIP status code to the caller.

### Example request 

```bash
curl -X POST https://api.openai.com/v1/realtime/calls/$CALL_ID/reject \
  -H "Authorization: Bearer $OPENAI_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{"status_code": 486}'
```