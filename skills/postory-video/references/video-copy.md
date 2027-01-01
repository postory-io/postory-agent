# A video they want copied, or made again with something changed

## Which way

A video made from theirs (a copy, "the same but with …", other people or another place in it, "like this one") follows the clip itself by default: only it carries the original's shots, moves, timing, story and energy; stills and words alone leave the model to make up a different scene. Say in a line, with the price, that a cheaper way is stills and a description, fit only for a simple clip (one shot, little movement) and unpredictable: the result comes out only like the original. Without the clip only on their word, or when they want just its style or idea for a video of their own.

Following the clip goes one of two ways, the cheaper first:

- **Changed in place** (`change_video`): the clip itself redrawn with what they asked changed, every shot, move, cut, second and sound kept, for a fraction of a new take's price. The way for a clip the changers take (`flux` (words only, 1-15 s, cheapest), `omni` (words only, 1-15 s, rebuilds the place and captions, changes the music, no real face), `kling` (up to 4 photos, 3-20 s)) when what changes is said in words — another look for a person, another place, the words over it, a style — or a person or thing is put in from a photo on the changer that takes photos. Its prompt is a few plain sentences: what changes, each as it is to look, then that everything else stays exactly the same. All of a clip longer than they take, when they ask for the whole: cut it at a change of scene with `edit_video`, change each piece with the same words, and join them.
- **A new take following it** (the reference video, below): when one of theirs goes in by their Element, or when its words are to be said anew. Its music or voice to be another: references/video-sound.md first.

A shorter video than the original, or only a part of it: either way follows those seconds of the clip itself, never a description to save credits, unless they choose that. The seconds or moments they name go in; with none named, look at the whole and take the stretch that holds its joke or turn (moments apart from each other are cut out and joined in order). Say in a line which seconds, and cut it first with `edit_video`; once it is cut, quote with the cut piece's asset_id, never the whole clip's. A clip longer than 15 s, with neither a length, a part nor all of it asked for, is copied the same way: its best stretch of at most 15 s, one cut, and a line that the whole can go too, priced when they want it.

Asked for the plan or the price, answer with the one way you would take, in a few plain sentences: what they get, its model, what the whole job costs in credits and what you need from them. More than their plan or credits allow: the best version that fits comes first, with its price, then in a line what the whole would take. At most one other way, in one line with its own total; no list of models, sizes or prices a second unless they ask to compare.

## Look before writing

Look at it first (`read_video`, 3 credits for a short clip, or Social Scraper's get_video): its length and shape, who and what is in it, where the camera is and how it moves, what happens at each second and what it is all for (its joke or turn, who is shown what and how they take it), what is said and heard, what is written over it. A few lines of a summary are not looking: never plan the video, nor say you watched it, from them alone. What their clip shows is yours to find out, never a question to them: two readings that disagree, the one read from its frames is what happened.

## A copy

A new take following the clip (the way above says when):

- The clip itself goes in as the reference video: the model follows its shots, moves, timing and sounds, which words lose. No file yet: get it (from a link to a post, a connected Social Scraper gives the file's link (its get_media), and `attach_media_from_url` with no post_id takes it into their Media; none connected: ask them for the video's file, or to connect one that downloads by link). Never a copy from a description instead, unless they choose that.
- HappyWan unless they name another; its card says how it follows a clip. The length of the clip it follows (the cut piece's, for a shorter copy), to the nearest second, and its shape. Its price, with the clip and without it, is the quote's (its reference_videos_credits the clip's part); never one worked out by you.
- The prompt names what differs, in enough detail that the model makes up nothing: "Follow the reference video shot for shot: the same framing, camera, action, timing, cuts, words and sounds. Change only this:", each change they asked for, whoever or whatever is replaced named by how it looks there and described as it is to look ("the blonde girl in the brown jacket is now @maya, in her own clothes"; a made-up person: age, face, hair, clothes; another place: what it is, its light, what is in it), new words said word for word, then "Everything else stays exactly as in the reference video." Never retell the clip, and never add a change they did not ask for. Swapping people or a place is the model's own work on the clip: no redrawn stills beside it.
- All of it, when they ask for the whole: one take where the chosen model follows its length (the reference video limit on its card; HappyWan's is 45 s); longer, cut it at a change of scene with `edit_video`, copy each piece on its own once it is cut, the first one first, and join them.

## Without the clip

They chose the cheaper way, or want only its style or idea: a new video from a description, on the model the defaults pick, with stills of the original as reference photos when its file is at hand or can be got (from a link to a post, a connected Social Scraper gives the file's link (its get_media), and `attach_media_from_url` with no post_id takes it into their Media; none connected: ask them for the video's file, or to connect one that downloads by link), unless they want none; no way to get it: a description alone.

- It is still the original's video, told in words: its camera (where it stands, how it moves, from which side it sees the person), each move and its moment, the timing, the sound and music, the words over it, kept unless they ask otherwise; only what they named changes, and a new idea of yours only on their word.
- The stills cost next to nothing beside the clip and show what words lose: the framing, the camera's angle, the light, the place, the things in it and each pose. `save_video_frame` for each still, `generate_image` with it in `images` where it is redrawn (a later one with the first redrawn beside it), their asset_ids in `reference_images`: its key moments, usually 3 (where it starts, the turn of the action, how it ends), one place or screen too that the video comes back to, each taken well inside its shot, never near a cut.
- A still with a person or writing over it is first redrawn from the same camera position and framing, with no writing (a picture's price): as the same place or the one they asked for in its stead, and each person in it as the one who takes their place, in the same pose and spot (nobody, in a still that shows only the place), so that the stranger never gets into the video; every later still is redrawn beside the first one redrawn, so the people and the place stay the same. One of a thing or a screen goes in as it is. Another place or person they ask for is no reason to leave the stills out.
- The prompt says which moment, at which second, each still shows. Say in a line that framing and places come close, while motion and timing are only described.

## Who goes in, and their voice

- Whoever or whatever goes in is their Element or photo, as a reference. When someone speaks there, the copy on HappyWan keeps the original's voice, a saved voice or a sample beside it changed nothing: a man in a woman's place spoke with her voice. Say so before they pay; the new person's own voice needs a new take with the words written out (references/video-sound.md). Words only written over it are nobody's speech. Nobody speaks there: no_speech true, or the new person's saved voice goes in.
- A copy with nobody replaced keeps the original's person: a stranger's face, offer a hero of theirs or a made-up one first.

## Words over it

Words written over the original are part of it: they stay, word for word, unless they want them changed or gone (then say before they pay that some may stay). Only another account's name, logo or watermark goes by itself.
