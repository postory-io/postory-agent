# Our models, upscalers, edits and Elements

Video models — what each is for, takes and does not take; the credits a second at each resolution, 9:16, sound on (the quote gives the exact price): a dearer one only where a cheaper one cannot do the work or they ask for top quality. What was learned about each is in its own card (references/kling.md, references/happywan.md, references/grok-imagine.md, references/seedance.md, references/kling-avatar.md):
- **Kling 4 Flash** (`kling/v4/flash`): the quick, cheap one: a realistic clip in about a minute at 720p, real people from their photo too. 3-20 s, 720p, 9:16, 1:1, 16:9, sound on or off (speech, noises and music of its own, as the prompt says).
  Takes: a start frame; up to 10 reference photos put into the scene; up to 5 reference videos to follow (each at least 3 s, together up to 20 s). Not: no end frame; no reference audio (their music or a voice-over, no lips synced, only laid on the finished clip, free). It carries a clip on from its last frame (a new shot, the motion not followed).
  Its prompt: in labelled blocks or as a paragraph, at most 10000 characters. Shows its price first. Now 720p 15 cr/s.
- **HappyWan** (`alibaba/happywan`): the default for a UGC video, one person talking to the camera; a real person from their own photo beside a product, a place and a voice, up to 45 s in one take; a video copied shot for shot from the clip itself, with another person, product or place in it. 2-45 s, 480p/720p/1080p, 9:16, 1:1, 16:9, sound on or off (speech, noises and music of its own, as the prompt says).
  Takes: a start frame and an end frame; up to 12 reference photos put into the scene; up to 5 reference videos to follow (together up to 45 s); up to 5 audio files (together up to 45 s): a voice it speaks new words in, or music the clip is made to. Not: -. It carries a clip on by following its end as a reference video.
  Its prompt: in labelled blocks or as a paragraph, at most 10000 characters. Shows its price first. Now 480p 8 · 720p 15 · 1080p 30 cr/s.
- **Kling 4** (`kling/v4`): Real people from their photo, speaking in your own voice. Faster than HappyWan, up to 1080p and 30 s. 3-30 s, 720p/1080p, 9:16, 1:1, 16:9, sound on or off (speech, noises and music of its own, as the prompt says).
  Takes: a start frame and an end frame; up to 10 reference photos put into the scene; up to 5 reference videos to follow (each at least 3 s, together up to 30 s); up to 3 voice samples (5-30 s each) it speaks new words in, never music. Not: -. It carries a clip on from its last frame (a new shot, the motion not followed).
  Its prompt: in labelled blocks or as a paragraph, at most 10000 characters. Shows its price first. Now 720p 24 · 1080p 36 cr/s.
- **Grok Imagine Lite** (`x-ai/grok-imagine-video-1.5-lite`): the one for real people; the cheapest: brings a photo to life. 1-15 s, 480p/720p/1080p, 9:16, 1:1, 16:9, sound on or off (speech, noises and music of its own, as the prompt says).
  Takes: a start frame. Not: no end frame; no reference photos (a photo only as its start frame); no reference video; no reference audio (their music or a voice-over, no lips synced, only laid on the finished clip, free). It carries a clip on from its last frame (a new shot, the motion not followed).
  Its prompt: as one paragraph, at most 2000 characters. Now 480p 3 · 720p 5 · 1080p 21 cr/s.
- **Seedance 2.6** (`bytedance/seedance-2.6`): the main model, best quality: realistic scenes, several shots in one clip, Elements, sound and dialogue. 4-30 s, 720p/1080p, 9:16, 1:1, 16:9, sound on or off (speech, noises and music of its own, as the prompt says).
  Takes: a start frame and an end frame; up to 9 reference photos put into the scene; up to 3 reference videos to follow (together up to 15 s); up to 3 audio files (together up to 15 s): a voice it speaks new words in, or music the clip is made to. Not: no photo of a real person (a made-up one only). It carries a clip on by following its end as a reference video.
  Its prompt: in labelled blocks or as a paragraph, at most 10000 characters. Shows its price first. Now 720p 38 · 1080p 94 cr/s.
- **Kling Avatar** (`fal-ai/kling-video/ai-avatar/v2/standard`): a talking photo: the photo speaks the given audio, lips synced, as long as the audio. 2-120 s, 720p, 9:16, 1:1, 16:9, always with sound.
  Takes: one photo of who speaks and the audio they say or sing (2-120 s), both needed; that recording itself is the clip's sound, and the clip is as long as it. Not: nothing else: no frames, no reference video, no continuing a clip. It does not carry a clip on.
  Its prompt: as one paragraph, at most 2000 characters. Shows its price first. Now 720p 9 cr/s.

Who takes what (cheapest first) — a model the chosen one cannot replace for a need is named from here:
- a reference video: HappyWan, Kling 4 Flash, Kling 4, Seedance 2.6
- reference photos: HappyWan, Kling 4 Flash, Kling 4, Seedance 2.6
- a voice to speak in (reference audio): HappyWan, Kling 4, Seedance 2.6
- music the clip is made to (reference audio): HappyWan, Seedance 2.6
- an end frame: HappyWan, Kling 4, Seedance 2.6
- a photo of a real person: Grok Imagine Lite, HappyWan, Kling 4 Flash, Kling 4
- continuing a clip: Grok Imagine Lite, HappyWan, Kling 4 Flash, Kling 4, Seedance 2.6

Upscale to 1080p (the same take, sharper; sound kept):
- ByteDance Standard (bytedance_standard): A modest quality boost, super cheap. Clips up to 180 s (over 30 s split into parts and joined back). Now 1 cr/s to 1080p.
- Flux Upscale (flux): The best quality, fast: faces and text come out sharpest. Clips up to 120 s (over 20 s split into parts and joined back). Now 11 cr/s to 1080p.

Change inside a video (the same clip, its motion and sound kept; one change per run, say what stays):
- FLUX Video Edit (flux): Change what your words say: add, remove or swap a thing, restyle the scene. Cheap. Its music and voice stay. Clips 1-15 s, words only. Now 5 cr/s of the clip.
- Gemini Omni Edit (omni): Rebuild the place, the look or the words over it from your words, same motion and sound; its music too, for a tune of its own choosing, the speech kept. No real person's face. Clips 1-15 s, words only. Now 360p 5 · 720p 13 · 1080p 19 cr/s of the clip.
- Kling 4 Flash Edit (kling): Swap a person or a thing for the one in your photo, same motion. Takes photos. Clips 3-20 s, up to 4 photos. Now 19 cr/s of the clip.

Image models (default Nano Banana 3; each takes up to 3 photos):
- Nano Banana 3 (`google/gemini-nano-banana-3`): 1K 7 · 2K 9 · 4K 20 cr a picture
- GPT Image 2.6 (`openai/gpt-image-2.6-flare`): 1K 17 cr a picture
- Grok Imagine Image 2.0 (`x-ai/grok-imagine-image-2.0`): 1K 8 · 2K 11 cr a picture
- Seedream 5.5 (`bytedance-seed/seedream-5-5`): 2K 7 cr a picture
- FLUX 3.1 Image (`black-forest-labs/flux-3-1-image`): 1K 3 · 2K 6 · 4K 17 cr a picture
Seedream 5.5 draws fine detail large and keeps a face from a photo; FLUX 3.1 Image is the cheapest and fastest, spells words and edits cleanly: drafts, many tries; GPT Image 2.6 for words on the picture and fine edits; Nano Banana 3 a strong all-rounder; Grok Imagine Image 2.0 another look. For the first picture of something that matters, offer to try one prompt on two or more and let them pick.

Edits (free, no AI): join, trim, cut out or replace parts of their videos, up to 10 parts. The clips keep their quality, and only clips of the same frame size and format join: clips from one model at one shape and resolution. A cut falls within half a second of the second asked.
Elements: a name, an @name, a category (character, prop, location, brand, voice, other), a text and up to 4 files. @name in an image or video prompt brings its files; a brand is a style, not an object; a voice is one audio sample (MP3 or WAV, 2-15 s) that a model taking reference audio speaks in, the other models only its text.
Sound: a hero's voice is made with `generate_voice`. Postory makes no music or long voice-over itself: a file they have, uploaded to their Postory Media, is used as it is. None yet: a connector of this app makes one on their account there, Suno (songs), ElevenLabs (music, voice-over) or Higgsfield (music, effects); not connected, tell them to add it. Then either lay it over a finished video (`edit_video` with audio, free: replace its sound, under it for music, over it for a voice-over) or give it as reference audio to a model that takes a voice or music. A video's own whole sound is copied out of it as an MP3, free: `edit_audio` with the video's library asset_id (or draft media_id) as the part's audio_id; to put it on another video, `edit_video` on that one with audio {audio_id: the new asset's id, mode, loop, fade_out 2 with a loop}. Its music without the voice, or its voice alone: the same `edit_audio` with keep `music` or `voice`, paid by its seconds (26 s: 3 credits, a minute: 7, five minutes at most: 32; free when there is none in it): their own ask for it is the yes, your own idea is offered with its price; `pending`: the same call again. More: references/video-sound.md.
Captions of what is said in a finished video, in real letters: `edit_video` with captions, free; its shape (9:16, 1:1, 16:9) and speed (0.5-2x) change the same way. So a clip that will have captions is made with "No subtitles or captions." in its prompt: a model breaks long text. Not available: titles nobody says, laid over a finished video. Those few words go into the clip's prompt on a model known to draw words; where they cannot, say so plainly.

Which model fits which kind of work (learned from real use; for its work it wins over the defaults):
- Copying a clip — Gemini Omni Edit (360p 5 · 720p 13 · 1080p 19 cr/s of the clip), FLUX Video Edit (5 cr/s of the clip), HappyWan (480p 15 · 720p 30 · 1080p 60 cr/s of a copy, the clip's own seconds in it): Copying a clip with its look, place or captions changed: Gemini Omni Edit costs about a quarter of a HappyWan 480p copy at 360p, still less at 720p (the clip it follows is not billed). It takes up to 15 s (a longer clip is cut at scene changes and joined), refuses a real face and long numbered prompts; FLUX Video Edit fixes captions. HappyWan copies for an Element, a voice or new spoken words. (`omni`, `flux`, `alibaba/happywan`)
- Changing one thing in a clip (a caption, a fix, a face or object) — FLUX Video Edit (5 cr/s of the clip), Gemini Omni Edit (360p 5 · 720p 13 · 1080p 19 cr/s of the clip), Kling 4 Flash Edit (19 cr/s of the clip): One thing changed in a clip that stays (a meme's caption fixed or added, a person or object swapped): FLUX Video Edit, cheapest at the clip's own size, fixed captions from words alone (fal's FLUX, same price, swapped two people). Gemini Omni Edit changes place or look, cheapest only at 360p, refuses a real face. Kling 4 Flash Edit puts in a person or thing from a photo, at a take's price or more. (`flux`, `omni`, `kling`)
- An ad or promo video — HappyWan (480p 8 · 720p 15 · 1080p 30 cr/s), ByteDance Standard (1 cr/s to 1080p), Flux Upscale (11 cr/s to 1080p): An ad or promo clip: HappyWan drafted at 480p, the kept take upscaled to 1080p, with ByteDance Standard (cheapest, a modest boost) or FLUX Upscale (sharper faces and text); either costs far less than making it at 1080p. HappyWan is slow and weak at small print, so labels stay large. (`alibaba/happywan`, `bytedance_standard`, `flux`)
