## Hang up call

`POST https://api.openai.com/v1/realtime/calls/{call_id}/hangup`

End an active Realtime API call, whether it was initiated over SIP or WebRTC.

### Path parameters

- **call_id** (string, required): The identifier for the call. For SIP calls, use the value provided in the realtime.call.incoming webhook. For WebRTC sessions, reuse the call ID returned in the Location header when creating the call with POST /v1/realtime/calls.

### Returns

Returns 200 OK when OpenAI begins terminating the realtime call.

### Example request 

```bash
curl -X POST https://api.openai.com/v1/realtime/calls/$CALL_ID/hangup \
  -H "Authorization: Bearer $OPENAI_API_KEY"
```