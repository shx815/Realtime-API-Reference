## conversation.item.input_audio_transcription.segment

Returned when an input audio transcription segment is identified for an item.

- **content_index** (integer): The index of the input audio content part within the item.
- **end** (number): End time of the segment in seconds.
- **event_id** (string): The unique ID of the server event.
- **id** (string): The segment identifier.
- **item_id** (string): The ID of the item containing the input audio content.
- **speaker** (string): The detected speaker label for this segment.
- **start** (number): Start time of the segment in seconds.
- **text** (string): The text for this segment.
- **type** (string): The event type, must be conversation.item.input_audio_transcription.segment.


### OBJECT conversation.item.input_audio_transcription.segment
```json
{
    "event_id": "event_6501",
    "type": "conversation.item.input_audio_transcription.segment",
    "item_id": "msg_011",
    "content_index": 0,
    "text": "hello",
    "id": "seg_0001",
    "speaker": "spk_1",
    "start": 0.0,
    "end": 0.4
}
```