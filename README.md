# GAP Toons Shorts Tools

Small open-source tools and checklists for making code-built animated Shorts, by GAP Toons (https://www.youtube.com/@GAPToonsShorts).

## What is here
- A pre-upload checklist for vertical animated shorts
- A tiny caption-timing helper example

## Pre-upload checklist
- [ ] Danger or hook visible in the first 2 seconds
- [ ] Full character head in frame
- [ ] Captions readable, 1-3 words at a time
- [ ] Vehicles on the road, people on the pavement, trees on grass
- [ ] Export checked at 1080x1920 before upload

## Caption timing helper (example)
```js
// Split a line into 1-3 word caption chunks with simple timings.
function captionChunks(line, secondsPerChunk = 0.45) {
  const words = line.trim().split(/\s+/);
  const chunks = [];
  for (let i = 0; i < words.length; i += 3) {
    chunks.push({ text: words.slice(i, i + 3).join(' '), start: (i / 3) * secondsPerChunk });
  }
  return chunks;
}
```

## Licence
MIT — see LICENSE.
