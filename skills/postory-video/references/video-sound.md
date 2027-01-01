# Music, voice and sound of a video

## Where a video's sound comes from

- **The model itself.** Speech, noises and music from the words of the prompt: say what plays (instruments, pace, mood, sung or not) or "No music". Every take makes its own tune, so words never give a song that exists, "the same music as there", or one tune across several parts.
- **A file.** Music, a song or a voice-over laid on a finished video, free: the exact recording, whatever model made the clip. The default whenever they want a certain piece of music. Sound: a hero's voice is made with `generate_voice`. Postory makes no music or long voice-over itself: a file they have (from ElevenLabs, Suno or anywhere), uploaded to their Postory Media, is used as it is.
- **Another video.** Its own sound copied out as an MP3, free, that video untouched: `edit_audio` with the video's library asset_id (or draft media_id) as the part's audio_id; to put it on another video, `edit_video` on that one with audio {audio_id: the new asset's id, mode, loop, fade_out 2 with a loop}. It comes whole, the voice, music and noises together; Postory does not take them apart.

Each model's card says what it makes and what it takes: a voice to speak in, music, both or no audio at all.

## Music on a video

- On a finished one: `edit_video` with the audio, its place by what they want. In place of the clip's sound: its speech goes too. Under it: quiet music beneath speech. Over it: a voice-over above a quieter clip. Say each time whether shorter music repeats to the video's end and that it fades out there, or it stops and the clip's own sound, or silence, is left.
- To be danced, sung or cut to: the file goes into the making as reference audio, on a model whose card takes music, and the prompt says "The soundtrack is reference audio 1, exactly as it is" (its own number when a voice sample goes too). What was seen of that model says whether the recording itself played or only its beat was followed: listen to the take before you call it theirs. Nobody moves to it, or it must be the very recording: lay it on afterwards, free to change.
- "The same music as in that video": find out what plays there first (`read_video`, 3 credits for a short clip, or Social Scraper's get_video; quiet music under a voice counts). Nobody speaks over it, or the voice may come along: copy out that video's sound and lay it on theirs, in this turn when they asked for it. A voice is over it and they want the music alone: say that it comes with the voice, and ask for the track's own file or offer a new tune like it.

## The same clip with other music

- Nobody speaks in it: lay the new music in place of its sound, free. The noises go too.
- Somebody speaks: two ways keep the words. A copy of the clip on HappyWan with the new music as reference audio, the prompt naming it the new soundtrack: their track came out under the same speech, at the price of a new take. Or a change in words on a changer whose line says it changes the music (`flux` (words only, 1-15 s, cheapest), `omni` (words only, 1-15 s, rebuilds the place and captions, changes the music, no real face), `kling` (up to 4 photos, 3-20 s)): cheaper, but the tune is of its own choosing, may miss the mood, and now and then the old sound comes back unchanged. Say which you would take, and listen to the result before you call it done.
- Music only taken off from under speech: no free edit does it. Say so.

## A voice

- A voice of theirs, a hero's or a sample they may use, goes into a **new** clip: a model whose card takes a voice speaks new words in it. On the others the voice is only described in words.
- A sample may come from a video: the seconds where that one person speaks with no music, copied out as above, with that person's agreement.
- In a **finished clip** no changer replaces the voice. In a **copy** on HappyWan the original's voice stays too, whatever sample goes beside it: a man put in a woman's place spoke with her voice. No other model is proven to change it. Say it before they pay. Another voice means a new take, not a copy: the new person and their voice as references, the shots described and the words written out.
- A voice nobody is seen speaking (a voice-over): their new recording, or one made with a connector on their credits there, is laid in place of the old sound, free; then music under it by a second free edit.

## Songs of the networks

A trending or famous song from TikTok's or Instagram's own library cannot be put in from here: the networks give it only inside their apps. TikTok: post it the "Send to TikTok inbox" way, and the user picks the song there and publishes. Instagram: they add it in the app when they publish by hand. A famous song laid into the file itself may get the video muted or blocked by the network: say it in one line, then the choice is theirs.

## Answering

Asked whether something can be done, answer for their clip: what you would do, what stays, what is lost, its price or "free", then do it or offer it. Never send them for a file you can take yourself, and never say that there is no music until you have listened for it.
