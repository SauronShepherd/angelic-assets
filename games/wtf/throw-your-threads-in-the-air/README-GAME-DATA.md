# Threadvale game data

`game-data.json` is the editable source for rooms, room text, Spark/PySpark lesson text, hotspot areas and pentagram actions. The browser loads it after the page shell starts, so a room can be tested directly without completing previous rooms.

## Hotspot shape

```json
{
  "id": "pip",
  "name": "Pip the Lantern Mouse",
  "type": "person",
  "portrait": "assets/characters/example.webp",
  "area": { "left": 11, "top": 62, "width": 14, "height": 24 },
  "actions": [
    { "id": "inspect", "label": "Inspect", "icon": "🔎" },
    { "id": "talk", "label": "Talk", "icon": "🗣️" }
  ]
}
```

`left`, `top`, `width` and `height` are percentages of the room image, never pixels. Keep the complete rectangle inside `0..100`; the same values work on desktop and mobile. The engine renders the visual portrait at the centre of the rectangle and only activates the hotspot while the pointer is inside that rectangle.

Use `portrait` only for the character or prop that actually belongs to the hotspot. Do not reuse a character portrait for an unrelated object: if no dedicated asset exists, omit `portrait` and the engine uses the hotspot icon plus the room context in Inspect.

Supported action ids are `inspect`, `talk`/`speak`, and `activate`/`use`. Add at most four actions. Existing fields such as `intro`, `clue`, `topics`, `lines`, `requiresFlag` and `actionLabel` remain editable in the same hotspot object.

## Room text

Each room object contains its `id`, `room`, `description`, `background`, `story`, explicit `introPages`, `roleStart`, `lesson`, `gate` and `hotspots`. `introPages` is an array of one or more strings; the panel shows them in order with its next/skip controls. The `id` is also the direct-test key. A room should explain one independent Spark/PySpark threading secret in `lesson` and expose that idea through its evidence, conversations and gate.

## Direct testing

Open the game with `?test-room=gates`, `?test-room=condition` or any other room id. Optional role selection is `&role=junior`, `senior` or `architect`. The page exposes `window.ThreadvaleGame.openRoom("condition")` and `window.ThreadvaleGame.snapshot()` for browser-console checks.

After changing the JSON, run `node tools/threadvale-visual-test.mjs`. Pass room ids to test only selected rooms. Screenshots are written to `artifacts/threadvale-visual`.
