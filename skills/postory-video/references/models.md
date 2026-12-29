# Our models, upscalers, edits and Elements

Video models — what each is for, takes and does not take; about the credits a second at its default resolution, 9:16, sound on (the quote gives the exact price). What was learned about each is in its own card (references/kling.md, references/happywan.md, references/grok-imagine.md, references/seedance.md, references/kling-avatar.md):
- **Kling 4 Flash** (`kling/v4/flash`): the quick, cheap one: a realistic clip in about a minute at 720p, real people from their photo too. 3-20 s, 720p, 9:16, 1:1, 16:9, sound on or off.
  Takes: a start frame; up to 10 reference photos put into the scene; up to 5 reference videos to follow (each at least 3 s, together up to 20 s). Not: no end frame; no reference audio. It carries a clip on from its last frame (a new shot, the motion not followed).
  Its prompt: in labelled blocks or as a paragraph, at most 10000 characters. Shows its price first. About 14 credits/s.
- **HappyWan** (`alibaba/happywan`): the default for a UGC video, one person talking to the camera; a real person from their own photo beside a product, a place and a voice, up to 45 s in one take; a video copied shot for shot from the clip itself, with another person, product or place in it. 2-45 s, 480p/720p/1080p, 9:16, 1:1, 16:9, sound on or off.
  Takes: a start frame and an end frame; up to 12 reference photos put into the scene; up to 5 reference videos to follow (together up to 45 s); up to 5 audio files it follows (together up to 45 s). Not: -. It carries a clip on by following its end as a reference video.
  Its prompt: in labelled blocks or as a paragraph, at most 10000 characters. Shows its price first. About 8 credits/s.
- **Kling 4** (`kling/v4`): Real people from their photo, speaking in your own voice. Faster than HappyWan, up to 1080p and 30 s. 3-30 s, 720p/1080p, 9:16, 1:1, 16:9, sound on or off.
  Takes: a start frame and an end frame; up to 10 reference photos put into the scene; up to 5 reference videos to follow (each at least 3 s, together up to 30 s); up to 3 voice samples (5-30 s each) it speaks in. Not: -. It carries a clip on from its last frame (a new shot, the motion not followed).
  Its prompt: in labelled blocks or as a paragraph, at most 10000 characters. Shows its price first. About 24 credits/s.
- **Grok Imagine Lite** (`x-ai/grok-imagine-video-1.5-lite`): the one for real people; the cheapest: brings a photo to life. 1-15 s, 480p/720p/1080p, 9:16, 1:1, 16:9, sound on or off.
  Takes: a start frame. Not: no end frame; no reference photos (a photo only as its start frame); no reference video; no reference audio. It carries a clip on from its last frame (a new shot, the motion not followed).
  Its prompt: as one paragraph, at most 2000 characters. About 4 credits/s.
- **Seedance 2.6** (`bytedance/seedance-2.6`): the main model, best quality: realistic scenes, several shots in one clip, Elements, sound and dialogue. 4-30 s, 720p/1080p, 9:16, 1:1, 16:9, sound on or off.
  Takes: a start frame and an end frame; up to 9 reference photos put into the scene; up to 3 reference videos to follow (together up to 15 s); up to 3 audio files it follows (together up to 15 s). Not: no photo of a real person (a made-up one only). It carries a clip on by following its end as a reference video.
  Its prompt: in labelled blocks or as a paragraph, at most 10000 characters. Shows its price first. About 38 credits/s.
- **Kling Avatar** (`fal-ai/kling-video/ai-avatar/v2/standard`): a talking photo: the photo speaks the given audio, lips synced, as long as the audio. 2-120 s, 720p, 9:16, 1:1, 16:9, always with sound.
  Takes: one photo of who speaks and the audio they say (2-120 s), both needed; the clip is as long as the audio. Not: nothing else: no frames, no reference video, no continuing a clip. It does not carry a clip on.
  Its prompt: as one paragraph, at most 2000 characters. Shows its price first. About 8 credits/s.

Who takes what (cheapest first) — a model the chosen one cannot replace for a need is named from here:
- a reference video: HappyWan, Kling 4 Flash, Kling 4, Seedance 2.6
- reference photos: HappyWan, Kling 4 Flash, Kling 4, Seedance 2.6
- reference audio: HappyWan, Kling 4, Seedance 2.6
- an end frame: HappyWan, Kling 4, Seedance 2.6
- a photo of a real person: Grok Imagine Lite, HappyWan, Kling 4 Flash, Kling 4
- continuing a clip: Grok Imagine Lite, HappyWan, Kling 4 Flash, Kling 4, Seedance 2.6

Upscale to 1080p (the same take, sharper; sound kept):
- ByteDance Standard (bytedance_standard): A modest quality boost, super cheap. Clips up to 180 s (over 30 s split into parts and joined back).
- Flux Upscale (flux): The best quality, fast: faces and text come out sharpest. Clips up to 120 s (over 20 s split into parts and joined back).

Change inside a video (the same clip, its motion and sound kept; one change per run, say what stays):
- FLUX Video Edit (flux): Change what your words say: add, remove or swap a thing, restyle the scene. Cheap. Clips 1-15 s, words only.
- Gemini Omni Edit (omni): Rebuild the place, the look or the words over it from your words, same motion and sound. No real person's face. Clips 1-15 s, words only.
- Kling 4 Flash Edit (kling): Swap a person or a thing for the one in your photo, same motion. Takes photos. Clips 3-20 s, up to 4 photos.

Image models (default Nano Banana 3; each takes up to 3 photos):
- Nano Banana 3 (`google/gemini-nano-banana-3`): 1K/2K/4K
- GPT Image 2.6 (`openai/gpt-image-2.6-flare`): 1K
- Grok Imagine Image 2.0 (`x-ai/grok-imagine-image-2.0`): 1K/2K
- Seedream 5.5 (`bytedance-seed/seedream-5-5`): 2K
- FLUX 3.1 Image (`black-forest-labs/flux-3-1-image`): 1K/2K/4K
Seedream 5.5 draws fine detail large and keeps a face from a photo; FLUX 3.1 Image is the cheapest and fastest, spells words and edits cleanly: drafts, many tries; GPT Image 2.6 for words on the picture and fine edits; Nano Banana 3 a strong all-rounder; Grok Imagine Image 2.0 another look. For the first picture of something that matters, offer to try one prompt on two or more and let them pick.

Edits (free, no AI): join, trim, cut out or replace parts of their videos, up to 10 parts. The clips keep their quality, and only clips of the same frame size and format join: clips from one model at one shape and resolution. A cut falls within half a second of the second asked.
Elements: a name, an @name, a category (character, prop, location, brand, voice, other), a text and up to 4 files. @name in an image or video prompt brings its files; a brand is a style, not an object; a voice is one audio sample (MP3 or WAV, 2-15 s) that a model taking reference audio speaks in, the other models only its text.
Sound: a hero's voice is made with `generate_voice`. Postory makes no music or long voice-over itself: a file they have (from ElevenLabs, Suno or anywhere), uploaded to their Postory Media, is used as it is. Then either lay it over a finished video (`edit_video` with audio, free: replace its sound, under it for music, over it for a voice-over) or give it as reference audio to a model that takes it: the clip is made to that voice or music, lips synced.
Not available yet, say so when asked: captions.

Which model fits which kind of work (learned from real use; for its work it wins over the defaults):
- Copying a clip — Gemini Omni Edit, FLUX Video Edit, HappyWan: Copying a clip with its look, place or captions changed: Gemini Omni Edit costs about a quarter of a HappyWan 480p copy at 360p, still less at 720p (the clip it follows is not billed). It takes up to 15 s (a longer clip is cut at scene changes and joined), refuses a real face and long numbered prompts; FLUX Video Edit fixes captions. HappyWan copies for an Element, a voice or new spoken words. (`omni`, `flux`, `alibaba/happywan`)
- Changing one thing in a clip (a caption, a fix, a face or object) — FLUX Video Edit, Gemini Omni Edit, Kling 4 Flash Edit: One thing changed in a clip that stays (a meme's caption fixed or added, a person or object swapped): FLUX Video Edit, cheapest at the clip's own size, fixed captions from words alone (fal's FLUX, same price, swapped two people). Gemini Omni Edit changes place or look, cheapest only at 360p, refuses a real face. Kling 4 Flash Edit puts in a person or thing from a photo, at a take's price or more. (`flux`, `omni`, `kling`)
- An ad or promo video — HappyWan, ByteDance Standard, Flux Upscale: An ad or promo clip: HappyWan drafted at 480p, the kept take upscaled to 1080p, with ByteDance Standard (cheapest, a modest boost) or FLUX Upscale (sharper faces and text); either costs far less than making it at 1080p. HappyWan is slow and weak at small print, so labels stay large. (`alibaba/happywan`, `bytedance_standard`, `flux`)
