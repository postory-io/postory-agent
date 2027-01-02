# Seedance: what is known of it

- **Seedance 2.6** (`seedance-2.6`): the main model, best quality: realistic scenes, several shots in one clip, Elements, sound and dialogue. 4-30 s, 720p/1080p, 9:16, 1:1, 16:9, sound on or off (speech, noises and music of its own, as the prompt says).
  Takes: a start frame and an end frame; up to 9 reference photos put into the scene; up to 3 reference videos to follow (together up to 15 s); up to 3 audio files (together up to 15 s): a voice it speaks new words in, or music the clip is made to. Not: no photo of a real person (a made-up one only). It carries a clip on by following its end as a reference video.
  Its prompt: in labelled blocks or as a paragraph, at most 10000 characters. Shows its price first.

What was seen or read, with the day it was checked (a model changes: what a take shows now wins):
- Refuses any photo of a real person: an upload, any edit of one, a still cut from a clip with a person in it, and any reference video with a real person in it. A person Seedream 5.5 drew from words alone on our API account passes, saved as an Element (trusted 30 days from the draw; later untested); any edit of it does not. (checked 2026-12-27)
- Takes a start or end frame or references, never both: beside a frame the model silently drops every reference photo, video and audio, so Postory refuses an explicit mix and leaves implicit Element references out. (checked 2026-12-09)
- The music of a reference video, named in the prompt as the soundtrack, exactly as it is, with nothing else to be taken from that video, came as a tune like it, not the recording, under a wholly new picture. With no word about music it did not come (one take each), which is no promise that it never does. (checked 2027-01-02)
- A prompt that asks for the reference video itself with something changed ("follow it shot for shot, change only …") is refused as an edit, uncharged (seen once). Describe the new scene and say what to take from the clip, or make the copy on another model. (checked 2027-01-01)
- Speaks new words in the voice of reference audio (a Voice Element), lips synced. It moves to reference music too, but may refuse the take as copyrighted, even over a tune of the user's own (seen once; nothing is charged): then make the clip without that music and lay it on the finished one. (checked 2027-01-01)
- Its maker's advice: concise, nothing said twice; looks shown by reference photos rather than long words; exact seconds are followed only loosely. (checked 2026-12-27)
- Marks it reads in a prompt: {speech}, <sounds>, (music). (checked 2026-12-27)
- Continuing a clip it extends the clip itself, so the person in it stays; of a clip past 15 s it follows the last 15 s. (checked 2026-12-16)
- A photorealistic person with no reference can be refused as possibly copyrighted: give a reference Element Seedream 5.5 drew from words. (checked 2026-12-05)
