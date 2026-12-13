# When a take comes back wrong

Roll again or rewrite? If the prompt already says the right thing, it was a bad roll: run the same prompt once more (a new quote with the same arguments, then its token). If it fails the same way twice, or the prompt left a gap, change that sentence.

Find the sentence: write down what the model drew, find the words or the picture that told it to, fix that and leave the rest exactly as it was. Hand back the same prompt with only those sentences changed, and say which.

| What came back | Usual cause | Fix |
| Wrong colour, clothes or size | A word, or the picture | Fix the word; if the words say it, fix the picture |
| A street too short, people too close | The picture shows it so | A new picture with the distance |
| A bright colour goes white or drifts | The video model's habit | Fix the colour in a still and attach it |
| A prop disappears | No hand for it in some stage | A hand and a job in every stage |
| Someone goes the wrong way | Written from the map | Write it from the camera, match the picture |
| Shots in the wrong order | The scene opens with someone hidden | Open on them in plain view |
| Stop and go, pauses, looks at the lens | Stages end on poses | Continuous action, cut mid-movement |
| Two people move in sync | The same action given | Each their own action |
| A cut where one shot was wanted | The camera had to get around someone | Restage so everything is in view |
| Grinning or clowning | A genre word, or "celebrate" | Name the feeling and its visible cues |
| A camera or tripod in the frame | A camera was named | Describe the angle only |
| Too slow | Too many beats | Fewer, shorter stages |
| Words nobody wrote | A sound description read aloud | Reword the sound |
| Refused: may be related to copyright | A photorealistic person or a known look with no reference | A drawn reference Element, another look, or Grok Imagine Lite |
| Refused: a real person's photo | The model takes none | HappyWan with the photo as a reference, or Grok Imagine Lite with it as the start frame |

- The same note twice means the kind of fix is wrong: if you changed words, change the picture or the clock.
- They love the take but not the ending: trim it (`edit_video`) just before the unwanted part. A new ending: trim it just before, then a still of the last kept second (`save_video_frame`) as the next clip's start_image with only what happens next (on a model that takes no real person only with no person in it), then join; an ending they like with more to come: `generate_video` with continue_video the whole take (clips of the same model, shape and resolution).
- They love the middle: keep it by trimming, make a short new beginning that ends on the action the kept part starts with, join.
- One thing wrong inside a take they love (a prop, a face, the outfit, the colour): change just that in it (`change_video`); its motion and sound stay. Say what changes and what stays.
- They like an accident: write it into the prompt before the next take, or it will not come back.
- Check every take before calling it done: the prop is still there in the last shot, people go the right way, nobody says unwritten words.
