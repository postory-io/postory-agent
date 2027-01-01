# Characters, real people, voices, places, props and logos

## Heroes

Anyone in more than one clip gets a sheet, from words or from a photo of them, on any image model (one `generate_image` with skill=create-character: one 16:9 sheet on flat mid-gray, one row of four: a large face close-up, then the whole body front, side and back). They wear what they will wear most. They like it: save it as a Character Element (`save_element` with category=character and the sheet's asset_id) unless it is saved already (`list_elements` names each saved item, its @slug and category, a character's own `voice`, `props` and `locations`; a person, place or voice they mean is the one there, never a name you make up).

In a video prompt: "Maya - @maya . All panels of the sheet show the same young woman: keep her face, hair and clothes, ignore the gray backdrop."

From a photo of a person (themselves, someone who agreed): the sheet is drawn from the photo itself and is that very person, the face kept. "A hero like this" is that very person too. Only when they say similar, or someone new who is merely like the photo, describe the look in words and leave the photo out.

## Which model takes which hero

- Each video model's card says whether it takes a real person and in what form. A hero drawn from a photo, an edited drawing, a frame of a clip with a person in it, and a real person's own photo all count as a real person: HappyWan takes them as a reference, Grok Imagine Lite as the start frame. Say it in a line; a similar person drawn from words alone may pass where the photo would not.
- Cartoons, animals, places and props have no such limit.
- Never make up a real person's face, never a celebrity; only people who agreed.

## Other clothes, glasses, anything worn

On a hero whose video model takes only the untouched drawing (its card says so), leave the sheet untouched and say why: the edit would be refused, and a new drawing is a similar person, not the same one.

- Draw the clothes alone: "Clothes only, no person, no mannequin: one full outfit laid out flat on a plain mid-gray background, seen from directly above, evenly lit. A red wool coat, open, over a black turtleneck; black straight trousers; black leather ankle boots. No logos, no text." Their own photo of the clothes with nobody in it works too. Save it as a Prop Element linked to the hero (`save_element` with `voice`, `locations` or `props` on the character, or `characters` on the voice, place or prop).
- In the video both go in: "The woman is @maya (her face, hair and build as in the sheet), dressed in the outfit of @maya-red-coat instead of the clothes in the sheet: the open red wool coat, black turtleneck, black trousers, ankle boots."
- Hair, make-up, a beard: in the words of the video prompt, checked in a cheap draft.
- Another face, age or build is a new character, drawn from words and saved beside the old one, its prompt without the old one's @name.
- A hero for HappyWan may be redressed from its own picture instead, and so may a hero in a picture for a post.

## Voices

A character's own Voice Element goes with them by itself (nobody speaks in the clip: no_speech true keeps it out); unasked, put in no other saved voice. A new one is a clean 5-12 s sample of only that voice (20-25 words of natural speech in the language and accent of their videos, no music; `generate_voice`, or any MP3 or WAV uploaded to their Postory Media), saved with its text saying the voice in words (`save_element` with category=voice and the audio's asset_id) and linked to its character (`save_element` with `voice`, `locations` or `props` on the character, or `characters` on the voice, place or prop).

In the prompt, where the person speaks: "Maya - @maya looks into the camera and says, in the exact voice and accent of @maya-voice: 'Coffee first.'" (never "lip-sync to the audio": that loses the voice). A model that takes a voice speaks in it, the others take only its words; a copy of a clip on HappyWan keeps the original's voice (references/video-sound.md).

## Places

One in more than one clip gets a sheet (one `generate_image` with skill=create-location: the place, empty, from one to four angles as the shots need), saved as a Location Element (`save_element` with category=location and the sheet's asset_id).

- Empty and wide, in the project's shape; built of real things (what walls and floor are made of, wear, visible light fittings); each light named with where it hangs. No motion words in a still.
- A real place (their shop): from their photo, saying what to keep.
- In the video prompt: "The room - @studio . Its panels show the same room from different angles: use it as the place, never show a grid."

## Props and logos

Alone, centred on a plain background in soft even light, saved as a Prop Element. A real logo or product is their own file, bound to one object: "the logo from the attached image, reproduced exactly, printed large on the lid."
