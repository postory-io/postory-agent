# A video of several scenes, voices, words on screen, other looks

A video of several scenes (a short film, a long ad, a music video): one scene at a time, joined.
1. The story as beats, in their words: that list is the contract. Beats in one place and time are one scene: one generation, or parts as the skill's body says.
2. What recurs (people, places, props) made and saved as Elements first; the look in one or two sentences used in every prompt.
3. The shot list with the price, their notes, then cheap drafts scene by scene, each with only the references it needs.
4. The takes they like: upscale all of them or none, then join on hard cuts with `edit_video`. Only clips of one model, shape and resolution join.
5. Put the finished video on a post (`create_draft` with its `asset_ids`) or leave it in their Media. Music or a voice-over over the whole cut is laid on the joined video (`edit_video` with audio: under for music, over for a voice-over). Captions of what is said go on last, on the joined video (`edit_video` with captions, free); other words on screen, below.

Voices: the models make speech and lip sync inside the clip. A voice kept across scenes is a Voice Element named beside its speaker; with none, the same words for the voice in every scene. Music a clip should move to: "the soundtrack is the reference audio"; a voice-over or music file in their Postory Media goes in either way.

Words on screen: a few words, quoted exactly with where and how long, go into the prompt of a scene whose model is known to draw words; else draw them into a still in the shot's look with a model that spells and use it as a start or end frame, in a shot with no references. Longer titles nobody says: say plainly that Postory cannot add them.

Another look (animation, anime, claymation, watercolour): for one clip words carry it; for more, make the sheets and places in that style and the video follows. Describe the medium and what it is made of, never a studio, film, show or artist.
