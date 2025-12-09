## conversation.item.input_audio_transcription.delta

Returned when the text value of an input audio transcription content part is updated with incremental transcription results.

- **content_index** (integer): The index of the content part in the item's content array.
- **delta** (string): The text delta.
- **event_id** (string): The unique ID of the server event.
- **item_id** (string): The ID of the item containing the audio that is being transcribed.
- **logprobs** (array): The log probabilities of the transcription. These can be enabled by configurating the session with "include": ["item.input_audio_transcription.logprobs"]. Each entry in the array corresponds a log probability of which token would be selected for this chunk of transcription. This can help to identify if it was possible there were multiple valid options for a given chunk of transcription.
    - **bytes** (array): The bytes that were used to generate the log probability.
    - **logprob** (number): The log probability of the token.
    - **token** (string): The token that was used to generate the log probability.

- **type** (string): The event type, must be conversation.item.input_audio_transcription.delta.


### OBJECT conversation.item.input_audio_transcription.delta
```json
{
  "type": "conversation.item.input_audio_transcription.delta",
  "event_id": "event_CCXGRxsAimPAs8kS2Wc7Z",
  "item_id": "item_CCXGQ4e1ht4cOraEYcuR2",
  "content_index": 0,
  "delta": "Hey",
  "obfuscation": "aLxx0jTEciOGe"
}
```