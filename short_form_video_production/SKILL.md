# Short-Form Video Production

## Shape the script and narration

- Check the narration length before you render the video.

- Split a long script or trim it when the spoken length runs past the target length, and confirm the split or trim before rendering.

- Split long narration into chunks of about 300 characters and generate each chunk separately, then join the chunks in order.

- Keep one voice for one video and confirm the voice choice when the project changes.

- Write subtitles from the final spoken words, not from the draft script alone, and update the subtitles when the recording wording changes.

## Render the video

- Map the video stream from the base video and the audio stream from the narration explicitly when you merge them.

- Do not let the merge tool choose the audio by default, because the base video may carry its own audio track that then loops under the narration.

- Place the playback header at the start of the file with faststart so chat players can play the file from the beginning.

- Vary the visuals across the video or confirm that a loop is intended, because one short clip repeated for the whole video reads as looped even when the audio is correct.

- Check the subtitle size on a real frame and keep the subtitles readable at a glance.

## Verify the final file only

- Extract the audio from the final rendered file and transcribe that extracted audio.

- Compare the transcription to the script for wording, repetition, and order.

- Do not claim the audio is fixed based on the standalone narration file alone.

- Compare the audio in each segment of the final file against the narration source to confirm the narration is present in every segment.

- Re-render any segment that carries base audio instead of narration, using the explicit audio mapping above.

- Derive subtitle timing from the transcribed speech timing of the final narration.

- Do not estimate subtitle timing from script length, because estimated timing can drift from the spoken timing.

- Inspect the final file from the start to confirm it opens, plays, and ends cleanly.

- Never tell the user a defect is fixed until the final file passes every check in this section.

- If the user reports the same defect again, check which file version the user actually opened before re-rendering.

## Deliver a clean preview

- Send each revised preview under a new unique filename.

- Never resend a corrected video under the same filename as an earlier version, because the app may keep playing the cached earlier version.

- Tell the user which version to open so the new version is easy to tell apart from earlier versions.

- Hand the final approved file to the publishing step unchanged.

- Confirm that the scheduled file is the final approved version, not an earlier version.

## Available connectors

- [Instagram](/opt/hatch/connectors/instagram/CONNECTOR.md) for publishing reels and stories.

- [Canva](/opt/hatch/connectors/canva/CONNECTOR.md) for designing a summary image to pair with a video.

- Use `muse.connector_search` to find other connectors and `muse.skill_search` to find related skills.

- If nothing here fits, look on the web for a maintained API or MCP server and set it up with [Custom Connectors and MCPs](/opt/muse/skills/custom-connector-setup/SKILL.md), or build a custom connector.

## Alternatives for better results

- Split a long story into a series instead of squeezing it into one video.

- Combine split parts into one fuller version when each part feels too short, and remove part previews and cross references from the combined script.

- Pair a video with a still summary for viewers who skip video.
