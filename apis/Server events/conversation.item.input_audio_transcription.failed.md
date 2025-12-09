## conversation.item.input_audio_transcription.failed

Returned when input audio transcription is configured, and a transcription request for a user message failed. These events are separate from other error events so that the client can identify the related Item.

- **content_index** (integer): The index of the content part containing the audio.
- **error** (object): Details of the transcription error.
    - **code** (string): Error code, if any.
    - **message** (string): A human-readable error message.
    - **param** (string): Parameter related to the error, if any.
    - **type** (string): The type of error
- **event_id** (string): The unique ID of the server event.
- **item_id** (string): The ID of the user message item.
- **type** (string): The event type, must be conversation.item.input_audio_transcription.failed.


### OBJECT conversation.item.input_audio_transcription.failed
```json
{
    "event_id": "event_2324",
    "type": "conversation.item.input_audio_transcription.failed",
    "item_id": "msg_003",
    "content_index": 0,
    "error": {
        "type": "transcription_error",
        "code": "audio_unintelligible",
        "message": "The audio could not be transcribed.",
        "param": null
    }
}
```