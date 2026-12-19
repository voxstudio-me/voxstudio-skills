---
name: fix-this-sentence
description: Repair spoken dialogue in an open VoxStudio video project by regenerating the voice and replacing the original-language caption together. Use for "fix this sentence", correcting a misspoken line, or changing misheard or misread words or characters. If several cues match, ask the user to choose one or more before editing. AI Chat and MCP apply the replacement immediately; the editor sheet is a separate review flow.
---

# Fix this sentence and misheard words

Use this skill when the user wants to change what was said on the timeline: rewrite a sentence, correct a wrong word, or fix a misheard character. The repair regenerates that cue's speech in the original voice and writes the same text onto the original-language caption. Picture, later timing, and the source Session stay unchanged.

This is editor work. Keep the VoxStudio video project open and visible. Core transcription/knowledge MCP connections cannot edit the timeline; use in-app AI Chat or the native editor MCP (`voxstudio_native` / `/native/mcp` or `/app/mcp`).

## Apply immediately in chat and MCP

In-app AI Chat and MCP call `fix_this_sentence` and **apply** the new speech and caption as soon as the tool succeeds. Do not open the editor review sheet, do not wait for Generate / Listen / Apply, and do not tell the user to confirm in the UI.

The timeline toolbar, inspector, and caption context menu still use the sheet: the user edits, generates, auditions, then clicks Apply. That review path is only for those UI entries.

`update_text` changes caption text only. `remove_words` cuts audio. Neither regenerates the spoken line. Use `fix_this_sentence` whenever the voice must match the new words.

## Find the target cues

1. If a matching skill is listed, `read_skill` with id `fix-this-sentence` before editing.
2. Call `get_timeline` with `captionDetail: true`. Page with `startFrame` / `endFrame` when the caption list is truncated. Use only original-language source captions. Skip translation or dub caption tracks.
3. Match the user's target against those cues:
   - a quoted sentence or distinctive phrase
   - a wrong word or character they want replaced
   - a time, speaker, or "this line" / playhead cue when they pointed at one
4. `get_transcript` can confirm the spoken words. Prefer caption clip IDs from `get_timeline`; `fix_this_sentence` takes the caption `clipId`, not a transcript word index.
5. Never invent clip IDs. Pass IDs back exactly as returned.

## One match vs several matches

Count the source cues that match the user's target.

- **Exactly one match:** build the full corrected sentence and call `fix_this_sentence` immediately. Do not ask for confirmation.
- **Two or more matches:** do not edit yet. Show a numbered list. Each row needs the cue's timeline time, current text, and clip ID. Ask the user to choose. They may select **one or several** rows, or all of them. Wait for that reply. Then apply only the chosen cues, one `fix_this_sentence` call per clip ID.
- **No match:** say so and ask for the exact words, a time, or a nearby phrase. Do not guess a cue.

If the user already named a unique time or clip, treat that as one match.

When several chosen cues need different replacements, apply the replacement that belongs to each cue. If the user asked to change every occurrence of a word, still list the matches first when more than one cue contains it, unless they already said to change all of them.

## Build the replacement sentence

`text` must be the **full corrected sentence** for that cue, not only the changed word.

- Sentence rewrite: use the user's new sentence, keeping the cue's language and punctuation style.
- Word or character fix: copy the cue's current text and replace only the requested span. Example: cue `Our boat leaves the pier at seven in the morning.` with "change seven to six" becomes `Our boat leaves the pier at six in the morning.`
- Keep surrounding words unless the user asked to rewrite the whole line.
- Do not translate the line unless the user asked to change the spoken language.

## Call the tool

For each chosen cue:

```json
{"clipId":"<caption clip id>","text":"<full corrected sentence>"}
```

Native MCP writes also need a fresh UUID `request_id`. Preserve that ID only when retrying the same write.

A successful result has `"applied": true` and the new caption text. Then the timeline already contains the new voice and caption. Report what changed. If generation fails, report the tool error and stop; do not fall back to `update_text` or a different voice.

Undo restores both speech and caption.

## Limits

Repair needs one unmuted 1× audio clip under an original-language caption, with the source file online. Unsupported language, overlapping cues, moved/trimmed captions, or a sentence longer than 30 seconds will fail. Very short sentences may need a nearby same-speaker reference already on the timeline.

Do not change translation tracks, ripple later clips, or edit the original Session transcript.

## Examples

- "Fix this sentence: Our boat leaves the pier at seven in the morning. It should say six."
- "把字幕里读错的『七點』改成『六點』，人声也一起改。"
- "Change every 'gonna' in the original captions to 'going to'." If more than one cue matches, list them and wait for a single- or multi-select before applying.
