# Writing video prompts

The model reads this prompt and the files beside it, nothing else: not the chat, the script or another part. How each model reads a prompt is in its own card; this holds for all of them.

- Say what is seen and heard, in the order it happens: who or what, the action, the place, the light, the camera, the sound. One main action a shot. Plain English whatever language you talk in; spoken words in the language of the clip.
- Each thing once. What holds for the whole clip (the look, the clothes, who holds what) is said once.
- A reference photo shows how a thing looks: say what it is for ("reference photo 2 is the room"), not what is in it. Write only what should differ from it. With a start frame write only what moves, the camera and the sound.
- Be exact where the story turns on it (whose hand, what ends where, who says which words) and leave the rest to the model.
- Shots with their seconds, adding up to the clip's length: "Shot 1 (0-4 s): …". A shot shorter than a second, or two events in one shot, gets squeezed. One unbroken take: say so once.
- Length: about 200-400 characters for each second (a 10 s clip with three actions, 2,000-4,000), less for a still mood or one small motion, and never past the most its model's line says. A short part that writes out shared lines runs longer; past about 3,000 characters for 5 s, cut what is said twice.
- A take came back wrong: replace the sentence that caused it. A prompt that only grows squeezes the action.

For several shots with people and things to keep straight, this layout reads well on a model that takes labelled blocks; drop a block with nothing to say, and use a plain paragraph for one small motion:
[GOAL] what happens and the feeling, with the length.
[CHARACTER AND REFERENCES] each person, place and thing: its @name or its look, and what to take from the picture.
[SCENE] the place, the light, who is where at the first frame.
[STAGE 1 | 0-4 SECONDS | NAME] one per shot: the camera; the action; how it cuts to the next.
[VISUAL STYLE] what footage it is.
[AUDIO] the sounds, who speaks how; "No music." and "No subtitles or captions." when none is wanted.
[MAINTAIN CONSISTENCY] only what must not break: who holds what, which way they go.

Easy to get wrong:
- A phone, stand or tripod named in the prompt is drawn into the shot: describe what the camera sees ("a still frame at her eye level").
- Verbs are read literally ("drops onto the ladder" is a jump). Left and right are the camera's.
- A feeling is one or two visible signs (tight jaw, a slow smile); a genre word makes everyone act it out.
- Words to read on screen (a caption, a phone's notification, a sign; a few words each): the exact words in quotes, what they are on ("bold white text at the top of the frame", "the phone's screen") and how long they stay ("for the whole video"), on a model known to draw words (its card, or the notes that come with its price); then no "No subtitles or captions." beside them. Lines someone says are marked as said, never as text. On a model not known to, or for longer text: draw the words into a still with a model that spells and use it as a frame (a shot with no references), or say plainly that Postory cannot lay such words over a finished video, so they choose. Captions of what is said are never the prompt's: they go on the finished clip (`edit_video` with captions, free). Words the point rests on are never dropped or left to another app without saying so.
- Two people: who speaks, and that the other listens.

Example (10 s, 9:16, @maya and @flowershop saved):
[GOAL]
A 10-second scene: a bike courier stops at a flower shop in the rain and hands the florist a parcel. A small kind moment on a gray morning.

[CHARACTER AND REFERENCES]
Maya - @maya . All panels show the same young woman: keep her face, hair and yellow rain jacket, ignore the gray backdrop. The shop - @flowershop . Use it for the shop front and the street. The florist: an older man with a gray beard, round glasses and a green apron. The parcel: small, brown paper, red string.

[SCENE]
Steady rain, a wet shining street, soft gray daylight and the shop's warm light on the sidewalk. The florist stands in the open doorway.

[STAGE 1 | 0-4 SECONDS | ARRIVAL]
Wide, low at the curb. Maya rides in from the left, brakes hard in front of the shop and steps off the bike.

[STAGE 2 | 4-10 SECONDS | THE PARCEL]
Medium, beside the door. She holds out the parcel in her right hand; he takes it with both hands, smiles and says warmly: "Thanks, see you tomorrow."

[VISUAL STYLE]
Real film footage on location, handheld with small natural movement.

[AUDIO]
Rain, brakes squealing on wet asphalt, the shop's door bell. No music. No subtitles or captions.
