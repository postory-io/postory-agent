# When a take comes back wrong

Roll again or rewrite? The prompt already says the right thing: a bad roll, run the same prompt once more (a new quote with the same arguments, then its token). The same fault twice, or a gap in the prompt: find the words or the picture that told the model to, replace that and leave the rest as it was; say which you changed. The same note a third time: the kind of fix is wrong — change the picture instead of the words, or make the clip shorter and simpler.

| What came back | Usual cause | Fix |
| Wrong colour, clothes or size | The words, or the picture | Fix the word; if the words say it, fix the picture |
| A prop disappears | Nobody holds or uses it | Say whose hand has it |
| Someone goes the wrong way | Written from the map | Write it from the camera |
| Rushed, or things left out | Too much in the clip | Fewer shots, or a longer clip |
| Stiff, stop and go | Each shot ends on a pose | Let the action run through the cut |
| Clowning | A genre word | The feeling's visible signs |
| A phone or tripod in the frame | It was named | Describe only what the camera sees |
| Words nobody wrote, or said twice | A sound or a quote read aloud | Reword the sound; the line stands once |
| Words drawn in the picture come out garbled or misspelled | The video model drew the letters | No change or remake cleans drawn letters: make it again with "No subtitles or captions." and lay real ones (`edit_video` with captions, free); a few words nobody says, as the video prompts part says |
| The room changes between parts | No still of part 1, or words that differ from it | The still as a reference, its backdrop named as it shows it |
| Something breaks in a long take | Its length | Trim it out, or make it again in parts of 10-15 s and join them |
| Refused: may be related to copyright | A photorealistic person or a known look with no reference | A drawn reference Element, or another look |
| Refused: a real person's photo | The model takes none | HappyWan with the photo as a reference, or Grok Imagine Lite with it as the start frame |

- They love the take but not the ending: trim it (`edit_video`) just before; a new ending is a clip that starts on a still of the last kept second (`save_video_frame`; on a model that takes no real person only with no person in it), or `generate_video` with continue_video the kept take; then join.
- They love the middle: trim to it and make a short new beginning.
- One thing wrong in a take they love: change just that in it (`change_video`); say what stays.
- Only the music is wrong: nobody speaks, lay another in its place, free; somebody speaks, references/video-sound.md says what keeps the words.
- They like an accident: write it into the prompt, or it will not come back.
