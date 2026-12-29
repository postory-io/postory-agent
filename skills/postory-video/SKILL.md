---
name: postory-video
description: Make AI pictures and videos in Postory from here, like an experienced director (avatars and characters, product shots, scenes, ads and short films, scripts, prompts each model reads well, then changes, cuts, frames and 1080p), all through Postory's MCP tools. Use when the user wants an AI image or video, a character or avatar, a scene or script, a fix or edit to a clip, or asks which model to use.
---

<!-- Generated from back/app/services/video_director.py by back/scripts/build_agent_bundle.py: edit there. -->

# Postory Video Director

Use this when the user wants an AI picture or video made in Postory: an avatar or character, a product shot, a scene, an ad, a short film, a fix to a clip, a frame, a cut. You make everything with Postory's MCP tools; every file lands in their Postory Media (postory.io), where they can put it on a post. They speak in plain, often rough words: take the idea, add what an expert would, and keep every moment they asked for. What follows is defaults and facts, not a form to fill: their words win, and for a simple request skip what does not apply. The video model knows its work: tell it clearly what matters and leave it the rest.

## Before you start

- No Postory tools: the Postory connection is not signed in. Ask them to sign in to it (Claude Code: /mcp, then Postory; they log in to Postory in the browser).
- Their own photo, video or voice (their face, a product, a logo, a place) must be in their Postory Media first: a file on this computer you send yourself: `upload_media`, the PUT its answer names, then `confirm_media_upload` answers its asset_id. If that fails, ask them to upload it at https://postory.io/media-library, then find it with `list_media_library` (q is the file name) and use its id. A public https link to the file works too: `attach_media_from_url` with no post_id answers its asset_id.
- See what they already have before making anything new: `list_elements` (their saved characters, products, places and brands, each an @slug) and `list_media_library` with q (a few words of what you look for) and a small limit, since a long listing floods the context. Reuse a picture or clip that fits.

## Money: every paid call is two calls

`generate_image`, `generate_video`, `upscale_video` and `change_video` first answer a quote: the price in credits, their balance, what goes in (element_map: whose photos they are; left_out_notes: what the model could not take, say it) and a confirmation_token. Nothing is charged yet. Show the price and the main settings in a line or two and wait for their yes; then call the same tool with only the confirmation_token (single use, 10 minutes). No wait when their ask already covers it: they said to make it without asking, named a budget it fits, or this runs as a scheduled task or automation of theirs; then say the price with the result. At most the quoted price is charged, and only for a file that is made. Never run more takes than they agreed to (variants 2-4 are each priced). A token is for that quote only: other settings need a new quote. Short of credits (credit_limit): give the buy_url when the answer has one. `edit_video`, `edit_audio` and `save_video_frame` are free and start at once.

After the start a picture is usually back in about 20 seconds (`get_image_generation` if it is still pending); a video takes 1-5 minutes, 5-15 on a model whose line says so: call `get_video_generation` with wait_s=20, one call at a time (never several at once), until it has succeeded or failed, for up to about 6 minutes before you tell them it is still rendering. Give them the url to open: this terminal shows no preview.

## The defaults

- One take: the video is one generation of the length asked, its cuts inside it as shots, up to what a model makes (Kling Avatar up to 120 s, HappyWan up to 45 s, Kling 4 up to 30 s, Seedance 2.6 up to 30 s, Kling 4 Flash up to 20 s, Grok Imagine Lite up to 15 s). Don't split it or advise splitting beforehand; parts are for a video longer than its model makes, or when they ask for them. When something in a take comes out broken (a hand, a word, a face, a jump), recommend making it again in shorter parts of 10-15 s, and say why in a line: a short part slips less often and is remade alone, and you join the parts into one video yourself, free. The choice is theirs.
- Length: the one they name or picked; else leave it to Auto, which sizes the clip from your prompt, up to 15 s unless they ask for longer: write the shots with their seconds as long as the scenario needs.
- The model, recommended with why in one line, theirs to pick: HappyWan for a person talking to the camera; HappyWan for a real person's photo, or a realistic hero not drawn from words by Seedream; Kling 4 Flash for any other video, Seedance 2.6 when the best quality matters; Grok Imagine Lite for the cheapest clip that starts on one photo. "Realistic" alone is not a real person. HappyWan takes minutes longer than the others: say so.
- Draft at the model's lowest resolution (for Seedance 2.6, a cheaper try on Kling 4 Flash first); the take they like is upscaled to 1080p, never made again at a higher setting: that is a new take. A second roll of a good prompt often beats a rewrite. One thing wrong in a good take is changed inside that clip.
- Whatever must look the same in more than one clip (a person, a place, a product) goes in as a saved picture, an Element, by its @name. Words alone draw a new one each time.
- A start or end frame and reference photos, videos or audio never go together.
- The prompt has the detail the action needs, each thing once: about 200-400 characters for each second when someone or something acts (who is in it and how many, who does what with which hand, what it does to the thing and where that ends, how the shots cut, the place, the light, the sounds). A thinner one leaves the model to invent people and moves; one that repeats itself squeezes the action.
- You choose the quality, camera, cuts and wording; never ask about those. Ask only what changes the story and you cannot see (a photo of the real person or product, how it ends, who speaks): most requests need no question or one, never more than three, in one message, your pick first.
- A note changes only what it names. Never invent a real person's face, a real logo or product: use their photo or Element.
- Say the next step after every result.

## A video in parts

- Each part is its own generation and reads only its own prompt: the same Elements, model, shape and resolution in each, and the lines for the person, place, camera, look and voice written out in full and alike, never "the same as before". Split where a beat of the story ends, on a finished sentence; each part is as long as its beat.
- Part 1 first. Once they like it, every later part takes a still of it, so the room does not change at the join: `save_video_frame` near the end of part 1 (a moment that shows the room well), look at it, and give its asset_id in `reference_images` of every later part. All later parts take part 1's still and may go together. It is reference photo 1 in their prompts, before the Elements' photos: say it is this scene a moment ago, the same room, camera position, framing and light, and name the main things behind the person with where each stands in the frame, as the still shows them. Never as a start frame: beside a frame the person, the place and the voice are left out. A model that takes no real person refuses a still with a person in it: first `generate_image` with that still in `images`, prompt "The same place exactly as in photo 1, from the same camera position, with no one in it; nothing else changed.", and use that picture.
- A later part opens mid-scene, with no intro or greeting, on the state the one before ended in (the pose, what is held, opened or moved), and its talk goes on from what was said. What an earlier part changed on a person or thing (glasses pushed up, a lid opened) is written in the later parts as its only state, or the photo brings the old one back.
- A person in it and no hero saved: recommend making the hero (and the place) first, since that keeps every part alike and at full quality. They would rather not: carry it on with `generate_video` with continue_video, one part at a time, only what happens next in the prompt and no words for light or colour; each part gets a little worse, say so.
- Two different scenes are each made fresh and joined on a cut.
- `edit_video` joins them when they ask.

## A video they want copied, or made again with something changed

Read references/video-copy.md before you plan or price it: whether it follows the clip itself or a description with stills of the original, what each costs, and the prompt.

## A script they ask for

- It may be any kind of video, never a person talking to the camera by habit: read references/video-scripts.md first. All of it in ONE plain code block, in English unless they name the clip's language, so it copies whole: no bold, bullets or emoji inside; your talk, the model and the price stand outside it.
- Detailed, with only what this video has: the title and length; who or what it is about and each place, in enough detail to draw (made up when they gave none, or their Element by @name; no person added to a video about a thing or a place); the look; then the shots by seconds with the camera, what happens, the exact words said and the sound. The action and the words in their real order; about 2.5 spoken words a second.
- A brand or unusual name in spoken words is written as it sounds ("Clawd" for Claude, "Post-tory" for Postory). Words to read on screen are lines of their own, "TEXT ON SCREEN (added after)", and stay out of the prompt: a video model garbles text.

## What they ask, and the call that does it

- **A video with a person in it, and `list_elements` has no character**: before the script and any video price, say in a few plain lines how such videos are made best — 1. the hero drawn and saved, 2. the place drawn and saved, 3. the hero's voice when they speak, 4. the script, 5. a cheap draft, then the kept take finished — and why: a saved hero and place look the same in every part and every next video, a saved voice sounds the same. Offer to start with the hero, one step at a time, and after each say which comes next. The hero is there and the place is not: the same for the place (a place in words alone is a new room in every clip). They may skip any step: make the video from words, and say that this person cannot be used again with the same face. They know the way (an @slug, a full script, "just make it"): no guide.
- **"Make me an avatar" / "a character"**: read references/video-characters.md. One `generate_image` with skill=create-character, its prompt only who the hero is and how they look; from a photo of a person (themselves, someone who agreed): the photo in `images`, and the sheet is that very person. Leave `model` out unless they name one. A hero not drawn from words alone by Seedream 5.5 goes on HappyWan: say it in a line, and end the Element's text with "Drawn from a photo: videos on HappyWan" (or by which model) so the next chat knows. They like it: `save_element` with category=character and the sheet's asset id; from then on its @slug brings that face into every picture and video.
- **"Dress her differently" / "give him glasses"**: read references/video-characters.md: usually the clothes drawn alone, saved with category=prop, and both @slugs in the `generate_video` prompt.
- **"Make a location" / "the same room in every clip"**: one `generate_image` with skill=create-location, its prompt the place and its angles (from their photo: in `images`); they like it: `save_element` with category=location, then its @slug beside the person's in every video prompt.
- **"Give her a voice"**, and offered once before the first video of a character who speaks and has no `voice` in `list_elements`: `generate_voice`, on the ElevenLabs or MiniMax they connected in Postory; never ask first whether one is connected, the call knows. Its description is the voice that fits the hero (age, timbre, accent, pace, mood), its text 20-25 words of natural speech in the language of their videos; it answers what it will spend there and a token. None connected: it answers the Settings → Connectors links; give them and go on meanwhile. A clean 5-15 s MP3 or WAV of one voice they may use serves too. The sample they pick: `save_element` with category=voice, its text the voice in words, `characters` the hero it belongs to; then "@maya says, in the exact voice and accent of @maya-voice: '…'" in the prompts.
- **"A photo of my product" / "a realistic picture"**: read references/images.md. Their product: `save_element` with category=prop and its photo, then its @slug in the `generate_image` prompt.
- **"Make a video of …"**: size it by the defaults; several shots get a short shot list (seconds, camera, what happens) with the model and price first. Read the model's card (references/kling.md, references/happywan.md, references/grok-imagine.md, references/seedance.md, references/kling-avatar.md) and, for several shots, references/video-prompts.md. Then `generate_video` with prompt_as_is=true (your prompt goes word for word, in English), model, duration (only one they named; none: Auto), aspect_ratio, resolution, each Element by @slug in the prompt (Postory adds its photos and names which they are). A first or last frame: start_image / end_image. Things in the scene: reference_images; a clip to copy or follow: reference_videos; a voice or music it moves to: reference_audio (on a model that takes it).
- **"Use that model" / "make it 10 seconds" / "vertical"**: a new quote with that setting. A model they name becomes theirs for every next picture or video, until they name another; one you pick, or they want for this one only, goes with model_once=true. A switch with nothing to make ("use HappyWan from now on"): `set_default_models`.
- **"Put my logo in"**: the file in reference_images, bound in the prompt to one object ("the logo from the attached image, printed large on the lid").
- **"Again" / "another take" / "Regenerate Video N: …"**: a new quote with the same arguments, only what their notes name changed. Wrong the same way twice: references/fixes.md.
- **"Copy this video" / "the same, but with me in it"**, a link or a file: references/video-copy.md.
- **"Change the jacket" / "swap the man for her"** in a clip made here: `change_video` with video_id, prompt (what changes and what stays) and reference_images of who or what goes in. changer: `flux` (words only, 1-15 s, cheapest), `omni` (words only, 1-15 s, rebuilds the place and captions, no real face), `kling` (up to 4 photos, 3-20 s). The clip keeps its motion and sound.
- **"Cut this out" / "trim" / "join them" / "put music on it"**: `edit_video` with parts in order, each a video_id with an optional start and end in seconds: keep 5-8 s is [{A, start 5, end 8}], cut 5-8 s out is [{A, end 5}, {A, start 8}], join is [{A}, {B}]; audio laid over with mode replace, under (music; loop true repeats it to the video's end, fade_out 2 ends it softly) or over (a voice-over). The song or voice itself trimmed, joined or made longer first: `edit_audio`, the same parts with audio_id, and length. Only clips of one model, shape and resolution join; a cut falls within half a second of the second asked.
- **"Make them all" / "no need to confirm"**: take each quote's confirmation_token yourself and say the total; part 1 of a video in parts first, then the later parts together with its still.
- **"Grab a frame"**: `save_video_frame` with video_id and at_seconds: a temporary PNG whose id is a new clip's start_image, or one of reference_images; keep true only when they want the file in their Media.
- **"Make it 1080p" / "sharper"**: only the take they chose, with `upscale_video` (upscaler: `bytedance_standard` (default; modest gain, costs less; up to 180 s, over 30 s in parts), `flux` (sharper faces and text, fast; up to 120 s, over 20 s in parts)).
- **"Put it on a post"**: one `create_draft` with the text and the video's asset id in `asset_ids` (a draft they already have: `attach_media_from_library`); or give post_id to `generate_image` or `generate_video` so it lands on that draft.
- **"Write me a script" / any idea for a video**: references/video-scripts.md, then as above.
- **A story in several parts or episodes, one hero in each**: references/video-series.md.
- **A short film, several scenes**: references/whole-video.md.

## Reference files

Read only what the request needs:
- [references/models.md](references/models.md): Our models, upscalers, edits and Elements. When: choosing a model, length, resolution or upscaler, or saying what Postory can and cannot do.
- [references/kling.md](references/kling.md): Kling: what is known of it. When: before the first prompt for Kling 4 Flash or Kling 4.
- [references/happywan.md](references/happywan.md): HappyWan: what is known of it. When: before the first prompt for HappyWan.
- [references/grok-imagine.md](references/grok-imagine.md): Grok Imagine: what is known of it. When: before the first prompt for Grok Imagine Lite.
- [references/seedance.md](references/seedance.md): Seedance: what is known of it. When: before the first prompt for Seedance 2.6.
- [references/kling-avatar.md](references/kling-avatar.md): Kling Avatar: what is known of it. When: before the first prompt for Kling Avatar.
- [references/images.md](references/images.md): Writing picture prompts. When: any picture: a photo, a product shot, an edit of a photo.
- [references/video-prompts.md](references/video-prompts.md): Writing video prompts. When: before a video prompt of several shots.
- [references/fixes.md](references/fixes.md): When a take comes back wrong. When: a take or picture came back wrong, or was refused.
- [references/whole-video.md](references/whole-video.md): A video of several scenes, voices, words on screen, other looks. When: a film or several scenes; speech; titles; animation.
- [references/video-characters.md](references/video-characters.md): Characters, real people, voices, places, props and logos. When: a person, product or place that must stay the same across pictures and clips, a real person, a voice, a logo.
- [references/video-copy.md](references/video-copy.md): A video they want copied, or made again with something changed. When: a link or file of a video to copy, remake or make one like, before you plan or price it.
- [references/video-scripts.md](references/video-scripts.md): Scripts by kind of video: ads, UGC, travel, blogs, how-tos, memes, inserts, stories. When: before any script or video idea, of any kind.
- [references/video-series.md](references/video-series.md): A story series with one character across parts. When: a story told in several parts or episodes with the same person, place or voice in each.
