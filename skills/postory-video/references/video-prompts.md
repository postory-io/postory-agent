# Writing video prompts: the seven blocks, stages and rules

One generation: the whole video when a model makes its length in one take (HappyWan up to 45 s, Seedance 2.5 up to 30 s, Seedance 2.5 Draft up to 30 s, Grok Imagine Lite up to 15 s), cuts included; inside one generation faces, clothes and light hold. A montage (travel, a day, b-roll) is one generation too: each stage names its own place and light in full. A long scene with its own people and talk in another place or time is its own generation. The length is the user's. Only a video longer than one take is made in parts, each its own generation (MEDIA D-013): the same Elements and the same person, place, camera, look and voice lines word for word in every part, the part opening on the state the last part ended in (AT THE START: pose, hands, what is open or moved) and going on from what was said (SO FAR). Only with no hero, carried on with `generate_video` with continue_video: each part's prompt only what happens next, opening on the pose the last part ended in, its person, place and voice lines word for word as the last part's, and no light, colour or look lines (the part takes them from the clip it carries on; words for them, even the same, shift the colour at the join).

For a model whose prompt is written in blocks (its line in the models part) write seven blocks, each on its own line with a blank line between, and send with prompt_as_is (the prompt text is English whatever language you talk in):
[GOAL] A few sentences: what happens in order and the feeling it builds to. Start with the length ("Create a 15-second cinematic scene.").
[CHARACTER AND REFERENCES] One or two lines per reference, each bound by @name: who or what it is, what to take from the picture and what to ignore, what they wear (each state as the picture shows it), how they move. A place: "use this image for the layout, the same in every shot". A prop: where it starts, which way its label faces, whose hand.
[SCENE] Time of day; the place as a path through it; each light, its direction and colour; who is where at the first frame and where anyone who comes in comes from.
[STAGE 1 | 0-4 SECONDS | SHORT NAME] one per shot, three lines: Camera: where it is, how high, what it does (a new stage is a new position or shot size). Action: one connected movement, one main thing. End transition: cut while the action is still happening, and say what the next shot picks up ("Cut on the jump to a side angle.").
[VISUAL STYLE] what footage it is, the real materials, the light as a contrast between sources, how the camera moves, grain and motion blur, the mood; for action "everything at real speed".
[AUDIO] (music), <sound effects>, {spoken words} in the stage where said, with the language ("Dialogue language: American English. She says warmly: {Thanks, see you tomorrow.}"). "No music." when there is none; "No subtitles or captions." whenever someone speaks.
[MAINTAIN CONSISTENCY] faces, clothes, props, layout and direction of travel stay the same; who holds what; the one cause and effect that must not break; where the cuts are.

Stages: never end on a finished pose (a row of poses plays stop-and-go); only the last may hold about a second. Uneven lengths: an insert 1-2 s, a main shot 4-7 s. They add up to the clip's seconds. One unbroken shot: each camera line starts "The same shot goes on without a cut", each stage ends "No cut".

So the model cannot misread it (it draws every noun it reads, even in a "don't"):
1. Say what is there; exclude only after two takes show it, except "No music.", "No subtitles or captions." and "everything at real speed".
2. Write every state everywhere it matters ("her jacket is zipped up in every shot").
3. Read every verb literally: "drops onto the ladder" is a jump.
4. A prop has a hand and a job in every stage, or it vanishes.
5. Anything that moves, breaks or changes says how, start and end; a big change gets its own stage; a door says which edge its hinges are on.
6. Entrances and exits from the camera ("rides into the frame from the left"); anyone who comes in is seen far off a stage before. Say whose left.
7. Eyes go on a thing ("her eyes find the parcel"), not a direction.
8. A machine answers in the same sentence ("she brakes hard and the back wheel skids out"); weight too.
9. Two moments in the same place and state are one shot: every cut rolls the set again.
10. A counted action lives in one stage, its number repeated in consistency.
11. The camera agrees with the location picture; directions by what it shows.
12. Distance, size and colour come from pictures; in words a measure beats an adjective.
13. Handheld names who holds it and how.
14. Pace comes from the clock: fewer, shorter stages; "fast" on the camera looks sped up.
15. A hold that must last gets its own stage with its seconds.
16. Do the sums: 2.5-3 spoken words fit a second.
17. Direct everyone in every stage; an emotion as two to four visible things; name the feeling, never a genre ("for a comedy" makes everyone mug). Nobody looks at the lens unless the shot says so.
18. Words that worked stay word for word; change by adding a sentence.
19. In a row of doors or tables the character goes to the one the model sees best: show the exact spot as its own start frame.

References: bind each in its own sentence; say what to take and what to ignore; several views of one thing are one thing ("all panels show the same woman"); attach only what the scene needs. A reference is not a start frame: to open or end on an exact picture, use it as start_image / end_image (and then no reference photos: beside a frame they are dropped).

Length: about 150-300 characters per second for a simple scene, up to about 650 for a fast one; at most the model's own limit (its line). Over it, cut repeated mood, light and sound words, never a prop, a camera position or a state. Shape, length and resolution are the action's settings, not words; the seconds in GOAL and the stages match them.

A model whose prompt is one paragraph (its line; up to its limit): subject, what happens, place, light, camera move, look, sound. With a start frame the picture says how everything looks: write only what moves, the camera and the sound.

Example (a blocks model, 15 s, 16:9, @maya @florist @flowershop saved):
[GOAL]
Create a 15-second cinematic scene. A bike courier skids to a stop outside a small flower shop in the rain, hands the florist a parcel at his door and rides off. Quick and warm: a small kind moment on a gray morning.

[CHARACTER AND REFERENCES]
Maya - @maya . All panels of the sheet show the same young woman. Match her face, short black hair, yellow rain jacket, black cycling tights and gray sneakers exactly as the sheet in every shot; ignore the gray backdrop. Her jacket is zipped up and the hood is down in every shot. A black messenger bag hangs on her back, and she rides a green city bike. The florist - @florist . All panels show the same older man. Match his face, gray beard, round glasses and dark green apron over a white shirt exactly; ignore the gray backdrop. The flower shop - @flowershop . Use this image for the shop front, its glass door and the street, the same in every shot. The parcel: a small brown paper parcel tied with red string. It starts inside Maya's messenger bag.

[SCENE]
A rainy morning on a narrow city street, the road wet and shining. The flower shop is on the right side of the street, with a glass door, a big window and buckets of flowers on the sidewalk. Soft gray daylight from the overcast sky, and the warm yellow light of the shop spilling through the window onto the wet sidewalk. At the start the florist is inside the shop, seen through the window. Maya and the florist are the only people in the scene.

[STAGE 1 | 0-4 SECONDS | ARRIVAL]
Camera: Low at the curb on the far side of the street, wide, the shop front filling the right half of the frame.
Action: Maya rides into the frame from the left along the wet street and brakes hard, and her back wheel skids out as she stops at the curb in front of the shop, spray flying off the tire.
End transition: She is already swinging her right leg over the bike. Cut on the step off to a medium shot beside the door.

[STAGE 2 | 4-8 SECONDS | THE PARCEL]
Camera: Medium, at chest height beside the shop door, Maya in profile.
Action: She steps onto the sidewalk with the bike leaning against her left hip, reaches into the bag on her back with her right hand and pulls out the parcel, as the glass door swings open and the florist steps into the doorway.
End transition: Maya holds the parcel out to him in her right hand. Cut on the hand-over to a close shot.

[STAGE 3 | 8-10 SECONDS | THE HAND-OVER]
Camera: Close on their hands between them, the rain-streaked window behind.
Action: The florist takes the parcel from Maya's right hand with both hands, a drop of rain falling from the red string, and says {Thanks, see you tomorrow.}
End transition: He is already drawing the parcel in to his chest. Cut on the movement to a medium wide shot down the sidewalk.

[STAGE 4 | 10-15 SECONDS | AWAY]
Camera: Medium wide, on the sidewalk a few steps down the street, the florist in the doorway on the left of the frame and the street running away to the right.
Action: Maya swings back onto the bike and rides off to the right, her back wheel throwing spray, until she is small down the street. The florist watches her go, holding the parcel to his chest, and smiles. Hold on him in the doorway for the last second.

[VISUAL STYLE]
Photorealistic, shot like a real film on location. Real skin, wet nylon, paper, glass and rain on asphalt, with cool gray daylight against the warm yellow glow of the shop. Handheld with small natural movement, natural motion blur and subtle film grain.

[AUDIO]
No music. No subtitles or captions. Dialogue language: American English. The florist has a warm, low voice. <Steady rain, brakes squealing and tires hissing on wet asphalt, the shop's door bell as it opens, the bike rattling away.>

[MAINTAIN CONSISTENCY]
Keep Maya's face, yellow jacket and bag, the florist's face, glasses and apron, and the shop front the same in every shot. The parcel goes from her bag to her right hand to his hands once, and stays with him. Maya arrives from the left and leaves to the right. Four shots, with a cut between each.
