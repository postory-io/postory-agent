# Our models, upscalers, edits and Elements

Video models — what each is for, takes and does not take, how its prompt is written; about the credits a second at its default resolution, 9:16, sound on (the quote gives the exact price):
- **Seedance 2.5** (`bytedance/seedance-2.5`): the main model, best quality: realistic scenes, several shots in one clip, Elements, sound and dialogue. 4-30 s, 480p/720p/1080p, 9:16, 1:1, 16:9, sound on or off.
  Takes: a start frame and an end frame; up to 9 reference photos put into the scene; up to 3 reference videos to follow (each up to 15 s); up to 3 audio files it follows (together up to 15 s). Not: no photo of a real person (a made-up one only). It carries a clip on by following its end as a reference video.
  Write the prompt in labelled blocks, at most 10000 characters. Shows its price first. About 35 credits/s.
- **Seedance 2.5 Flash** (`bytedance/seedance-2.5-flash`): faster and cheaper than the main, a little less detail: simpler scenes. 4-30 s, 480p/720p, 9:16, 1:1, 16:9, sound on or off.
  Takes: a start frame and an end frame; up to 9 reference photos put into the scene; up to 3 reference videos to follow (each up to 15 s); up to 3 audio files it follows (together up to 15 s). Not: no photo of a real person (a made-up one only). It carries a clip on by following its end as a reference video.
  Write the prompt in labelled blocks, at most 10000 characters. Shows its price first. About 10 credits/s.
- **Seedance 2.5 Draft** (`bytedance/seedance-2.5-draft`): a cheap rough take to check an idea before the real one. 4-30 s, 480p, 9:16, 1:1, 16:9, sound on or off.
  Takes: a start frame and an end frame; up to 9 reference photos put into the scene; up to 3 reference videos to follow (each up to 15 s); up to 3 audio files it follows (together up to 15 s). Not: no photo of a real person (a made-up one only). It carries a clip on by following its end as a reference video.
  Write the prompt in labelled blocks, at most 10000 characters. Shows its price first. About 16 credits/s.
- **HappyWan** (`alibaba/happywan`): a real person from their own photo beside a product, a place and a voice, up to 45 s in one take. 2-45 s, 480p/720p/1080p, 9:16, 1:1, 16:9, sound on or off.
  Takes: a start frame and an end frame; up to 12 reference photos put into the scene; up to 5 reference videos to follow (each up to 45 s); up to 5 audio files it follows (together up to 45 s). Not: -. It carries a clip on by following its end as a reference video.
  Write the prompt in labelled blocks, at most 10000 characters. Shows its price first. About 15 credits/s.
- **Grok Imagine Lite** (`x-ai/grok-imagine-video-1.5-lite`): the one for real people; the cheapest: brings a photo to life. 1-15 s, 480p/720p/1080p, 9:16, 1:1, 16:9, sound on or off.
  Takes: a start frame. Not: no end frame; no reference photos (a photo only as its start frame); no reference video; no reference audio. It carries a clip on from its last frame (a new shot, the motion not followed).
  Write the prompt as one paragraph, at most 2000 characters. About 4 credits/s.
Seedance (Seedance 2.5, Seedance 2.5 Flash, Seedance 2.5 Draft): Seedance refuses any photo of a real person: an upload, any edit of one, a still cut from a clip with a person in it (a person Seedream drew from words alone passes, saved as an Element). A photorealistic person with no reference can be refused as possibly copyrighted: give a drawn reference Element. Beside a start or end frame it drops every reference photo, video and audio unsaid, so one clip takes a frame or references, never both. It speaks new words in the voice of reference audio (a Voice Element), lips synced, and moves to reference music. Continuing a clip it extends the clip itself, so the person in it stays; of a clip past 15 s it follows the last 15 s.
HappyWan: HappyWan takes a real person's photo, as a reference or as the start frame, beside photos of products and places and a voice: the one to name when Seedance refuses a person, and for a real person's avatar (their photo saved as a character Element, the same face in every clip). Beside a start or end frame it takes no reference, so one clip takes a frame or references, never both. It speaks new words in the voice of reference audio, lips synced; past about 2.5 words a second the last words are cut. It adds sound of its own where none is written: say "No music" when none is wanted. Continuing a clip it extends the clip itself, of one past 15 s its last 15 s, and those seconds are paid too; with a voice sample or a photo the new part opens on a small jump, like a cut. Weak at small print and at fine work of the hands (keep the label large, one hand action at a time). A clip takes 5-15 minutes, a long 1080p one up to half an hour.
Grok Imagine Lite: Takes a real person's photo as the start frame. It makes its own voice: describe the voice in words. Continuing a clip it starts on the clip's last frame, at its own look and voice. Parts of one video go at 720p: at 480p a clip that starts on a frame comes out smaller than one from text, and the two cannot be joined.

Who takes what (cheapest first) — a model the chosen one cannot replace for a need is named from here:
- a reference video: Seedance 2.5 Flash, HappyWan, Seedance 2.5 Draft, Seedance 2.5
- reference photos: Seedance 2.5 Flash, HappyWan, Seedance 2.5 Draft, Seedance 2.5
- reference audio: Seedance 2.5 Flash, HappyWan, Seedance 2.5 Draft, Seedance 2.5
- an end frame: Seedance 2.5 Flash, HappyWan, Seedance 2.5 Draft, Seedance 2.5
- a photo of a real person: Grok Imagine Lite, HappyWan
- continuing a clip: Grok Imagine Lite, Seedance 2.5 Flash, HappyWan, Seedance 2.5 Draft, Seedance 2.5

Any model: a start or end frame and reference photos, videos or audio never go together (beside a frame they are left out). Parts of one video (continue) and clips to join stay on one model, shape and resolution.

Upscale to 1080p (the same take, sharper; sound kept):
- ByteDance Standard (bytedance_standard): A modest quality boost, super cheap. Clips up to 30 s.
- Flux Upscale (flux): The best quality, fast: faces and text come out sharpest. Clips up to 20 s.

Change inside a video (the same clip, its motion and sound kept; one change per run, say what stays):
- FLUX Video Edit (flux): Change what your words say: add, remove or swap a thing, restyle the scene. Cheap. Clips 1-15 s, words only.
- Kling 4 Flash Edit (kling): Swap a person or a thing for the one in your photo, same motion. Takes photos. Clips 3-20 s, up to 4 photos.

Image models (default Seedream 5.5; each takes up to 3 photos):
- Nano Banana 3 (`google/gemini-nano-banana-3`): 1K/2K/4K
- GPT Image 2.6 (`openai/gpt-image-2.6-flare`): 1K
- Grok Imagine Image 2.0 (`x-ai/grok-imagine-image-2.0`): 1K/2K
- Seedream 5.5 (`bytedance-seed/seedream-5-5`): 2K
Seedream 5.5 is the cheapest and the largest picture and keeps a face from a photo; GPT Image 2.6 for words on the picture and fine edits; Nano Banana 3 a strong all-rounder; Grok Imagine Image 2.0 another look. For the first picture of something that matters, offer to try one prompt on two or more and let them pick.

Edits (free, no AI): join, trim, cut out or replace parts of their videos, up to 10 parts. The clips are copied, never re-encoded, so only clips of the same frame size and format join: clips from one model at one shape and resolution. A start moves to the nearest key frame.
Elements: a name, an @name, a category (character, prop, location, brand, voice, other), a text and up to 4 files. @name in an image or video prompt brings its files; a brand is a style, not an object; a voice is one audio sample (MP3 or WAV, 2-15 s) that a model taking reference audio speaks in, the other models only its text.
Sound: a hero's voice is made with `generate_voice`. Postory makes no music or long voice-over itself: a file they have (from ElevenLabs, Suno or anywhere), uploaded to their Postory Media, is used as it is. Then either lay it over a finished video (`edit_video` with audio, free: replace its sound, under it for music, over it for a voice-over) or give it as reference audio to a model that takes it: the clip is made to that voice or music, lips synced.
Continuing a clip from its end (`generate_video` with continue_video): each model's line says how it carries a clip on.
Not available yet, say so when asked: captions.
