# Seedance: what is known of it

- **Seedance 2.6** (`seedance-2.6`): the main model, best quality: realistic scenes, several shots in one clip, Elements, sound and dialogue. 4-30 s, 720p/1080p, 9:16, 1:1, 16:9, sound on or off.
  Takes: a start frame and an end frame; up to 9 reference photos put into the scene; up to 3 reference videos to follow (each up to 15 s); up to 3 audio files it follows (together up to 15 s). Not: no photo of a real person (a made-up one only). It carries a clip on by following its end as a reference video.
  Its prompt: in labelled blocks or as a paragraph, at most 10000 characters. Shows its price first.
- **Seedance 2.6 Flash** (`seedance-2.6-flash`): the main model's scenes for less than half its price and faster; small print can blur. 4-30 s, 720p/1080p, 9:16, 1:1, 16:9, sound on or off.
  Takes: a start frame and an end frame; up to 9 reference photos put into the scene; up to 3 reference videos to follow (each up to 15 s); up to 3 audio files it follows (together up to 15 s). Not: no photo of a real person (a made-up one only). It carries a clip on by following its end as a reference video.
  Its prompt: in labelled blocks or as a paragraph, at most 10000 characters. Shows its price first.

What was seen or read, with the day it was checked (a model changes: what a take shows now wins):
- Refuses any photo of a real person: an upload, any edit of one, a still cut from a clip with a person in it, and any reference video with a real person in it (2026-12-27). A person Seedream drew from words alone passes, saved as an Element; any edit of that drawing does not. (checked 2026-12-12)
- A photorealistic person with no reference can be refused as possibly copyrighted: give a drawn reference Element. (checked 2026-12-05)
- Beside a start or end frame it drops every reference photo, video and audio unsaid: one clip takes a frame or references, never both. (checked 2026-12-09)
- Its maker's advice: concise, nothing said twice; looks shown by reference photos rather than long words; exact seconds are followed only loosely. Marks it reads: {speech}, <sounds>, (music). (checked 2026-12-27)
- Speaks new words in the voice of reference audio (a Voice Element), lips synced, and moves to reference music. (checked 2026-12-09)
- Continuing a clip it extends the clip itself, so the person in it stays; of a clip past 15 s it follows the last 15 s. (checked 2026-12-16)
- Flash alone: small print and labels can turn to garble for a moment. (checked 2026-12-25)
