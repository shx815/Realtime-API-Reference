## conversation.item.input_audio_transcription.completed

This event is the output of audio transcription for user audio written to the user audio buffer. Transcription begins when the input audio buffer is committed by the client or server (when VAD is enabled). Transcription runs asynchronously with Response creation, so this event may come before or after the Response events.

Realtime API models accept audio natively, and thus input transcription is a separate process run on a separate ASR (Automatic Speech Recognition) model. The transcript may diverge somewhat from the model's interpretation, and should be treated as a rough guide.

- **content_index** (integer): The index of the content part containing the audio.
- **event_id** (string): The unique ID of the server event.
- **item_id** (string): The ID of the item containing the audio that is being transcribed.
- **logprobs** (array): The log probabilities of the transcription.
    - **bytes** (array): The bytes that were used to generate the log probability.
    - **logprob** (number): The log probability of the token.
    - **token** (string): The token that was used to generate the log probability.
- **transcript** (string): The transcribed text.
- **type** (string): The event type, must be conversation.item.input_audio_transcription.completed.input_audio_transcription.completed.
- **usage** (object): Usage statistics for the transcription, this is billed according to the ASR model's pricing rather than the realtime model's pricing.
    - **Token Usage** (object): Usage statistics for models billed by token usage.
        - **input_tokens** (integer): Number of input tokens billed for this request.
        - **output_tokens** (integer): Number of output tokens generated.
        - **total_tokens** (integer): Total number of tokens used (input + output).
        - **type** (string): The type of the usage object. Always tokens for this variant.
        - **input_token_details** (object): Details about the input tokens billed for this request.
            - **audio_tokens** (integer): Number of audio tokens billed for this request.
            - **text_tokens** (integer): Number of text tokens billed for this request.
    - **Duration Usage** (object): Usage statistics for models billed by audio input duration.
        - **seconds** (number): Duration of the input audio in seconds.
        - **type** (string): The type of the usage object. Always duration for this variant.

### OBJECT conversation.item.input_audio_transcription.completed
```json
{
  "type": "conversation.item.input_audio_transcription.completed",
  "event_id": "event_CCXGRvtUVrax5SJAnNOWZ",
  "item_id": "item_CCXGQ4e1ht4cOraEYcuR2",
  "content_index": 0,
  "transcript": "Hey, can you hear me?",
  "usage": {
    "type": "tokens",
    "total_tokens": 22,
    "input_tokens": 13,
    "input_token_details": {
      "text_tokens": 0,
      "audio_tokens": 13
    },
    "output_tokens": 9
  }
}
```