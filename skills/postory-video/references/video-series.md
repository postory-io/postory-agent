# A story series with one character across parts

## Save what recurs first

A series lives on its hero looking and sounding the same in every part. Words alone draw a new person, room and voice each time; a saved Element brings the same one back by its @name.

- The hero: a sheet, saved as a Character Element (one `generate_image` with skill=create-character, then `save_element` with category=character and the sheet's asset_id), unless one is saved already (`list_elements` names each saved item, its @slug and category, a character's own `voice`, `props` and `locations`; a person, place or voice they mean is the one there, never a name you make up).
- The place they come back to: a location sheet, saved as a Location Element (one `generate_image` with skill=create-location: the place, empty, from one to four angles as the shots need, then `save_element` with category=location and the sheet's asset_id).
- A hero who speaks: their voice, saved and linked to them (`generate_voice`, or any MP3 or WAV uploaded to their Postory Media, `save_element` with category=voice and the audio's asset_id, `save_element` with `voice`, `locations` or `props` on the character, or `characters` on the voice, place or prop); with none, the voice described in the same words in every part.
- They would rather skip it: carry the story on with `generate_video` with continue_video, one part at a time, only what happens next in the prompt; each part gets a little worse, say so.

## Plan the whole story before part 1

- The story as beats, in their words: that list is the contract. Each part is one beat, split where a beat ends, on a finished sentence; each part as long as its beat.
- Write the list with each part's seconds and a line on the state it ends in (the pose, what is held, opened or moved), which the next part opens on.
- One model, shape and resolution for every part: only clips of one model, shape and resolution join, and a part on another model looks like another film. Every part's `generate_video` takes the same model, aspect_ratio and resolution as part 1.
- The look in one or two sentences, the same in every part.

## Each part's prompt, written out in full

Each part is its own generation and reads only its own prompt: not the chat, the script or another part.

- The same Elements in each, and the lines for the person, place, camera, look and voice written out in full and word for word alike in every part, never "the same as before". Only the action and the words said change.
- A later part opens mid-scene, with no intro or greeting, on the state the one before ended in, and its talk goes on from what was said.
- What an earlier part changed on a person or thing (glasses pushed up, a lid opened) is written in the later parts as its only state, or the reference picture brings the old one back.
- Spoken words fit the part's length: the model's card says how fast its speech runs.

## Between parts

- Part 1 first. Once they like it, every later part takes a still of it as a reference, so the room does not change at the join (`save_video_frame` near the end of part 1 (a moment that shows the room well), look at it, and give its asset_id in `reference_images` of every later part), and names the main things behind the person with where each stands in the frame, as the still shows them. The later parts may then go together.
- Every part made: offer to join them (`edit_video`); a series posted as separate episodes is joined only if they ask.

## Episodes posted one by one

Each episode is watched alone: it opens on its own hook in the first seconds and ends on its beat, never on "to be continued" alone. The series name and episode number go in the post's text, or on screen as a few quoted words in the prompt on a model known to draw words.

## When it breaks

- The room shifts between parts: the still as a reference, the backdrop written thing by thing as it shows it.
- The face drifts: the Element by its @name in every part, never a description instead of it.
- One part comes out broken: remake that part alone, shorter, with the same prompt and only the faulty line changed; the other parts stay.
