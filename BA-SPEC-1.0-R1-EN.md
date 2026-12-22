# Ba Open Format Specification 1.0
Revision identifier: **BA-SPEC-1.0-R1**

This revision was prepared on 21 December 2026. It was officially published on 22 December 2026 together with the BA Open Format License version 1.2. © 2026 Denis Aleksandrovich Alekseev (Den Alex), Ba project.

## 1. Scope
The .ba format is designed for exchanging multimedia books containing text, illustrations, music and sound effects linked to text fragments. Version 1.0 describes the container and schema produced by the Ba Reader 1.2.0 Workshop. This is a standalone specification and does not authorize copying Ba Reader code. The app version, license document revision, manifest format version and sync schema version describe different things. This revision does not define rules for future comic or visual novel formats.

## 2. Container and file names
A file with the `.ba` extension is a ZIP archive. Ba Reader uses DEFLATE (level 6) when creating an archive. That compression level is not a compatibility requirement. A new archive must contain the following files:
```
manifest.json
content/text.html
sync.json
images/cover/…      (if there is a cover)
images/…            (if there are illustrations)
audio/music/…       (if there is music)
audio/sfx/…         (if there are sound effects)
```
Every attachment reference must be a relative path inside the archive, with `/` as the separator and with no absolute path or traversal outside the archive. Path case must match the entry name. Do not use duplicate paths. Text and JSON use UTF-8. Attachments are binary files and readers may support different media formats. MP3, OGG, WAV, JPEG, PNG and WebP are preferred for compatibility. Codec support depends on the platform.

## 3. Metadata in manifest.json
Example:
```json
{
  "format_version": "1.0",
  "book_id": "example-001",
  "title": "Пример книги",
  "author": "Автор примера",
  "description": "Один абзац",
  "cover": "images/cover/cover.png",
  "language": "ru",
  "created_at": "2026-12-21T00:00:00Z",
  "audio_tracks": {"music": [], "sfx": []},
  "image_assets": ["images/scene.png"]
}
```
Required fields for a new file are `format_version` (version string), `book_id` (non-empty identifier string, which may be a UUID), `title`, `author`, `language`, `created_at` (ISO 8601), `audio_tracks` (object with `music` and `sfx` arrays of strings), and `image_assets` (array of strings). The `description` and `cover` fields are optional. If there is no media, the arrays must be empty. Use a language code such as `ru`. If supplied, the `cover` path must exist in the ZIP archive.

## 4. Text in content/text.html
The HTML contains paragraphs with unique identifiers, for example:
```html
<html><body>
  <h2 id="h-001">Глава 1</h2>
  <p id="p-001">Это синтетический абзац.</p>
</body></html>
```
The paragraph identifier serves as an anchor in sync.json. All anchors used in a new file must exist and be unique. Treat HTML as untrusted data. Do not execute scripts, allow automatic external requests or give the content access to application data. These restrictions guide safe implementations and do not invalidate older archives.

## 5. Synchronization in sync.json
```json
{
  "version": "1.0",
  "triggers": [
    {
      "id": "trigger_001",
      "paragraph_id": "p-001",
      "trigger_point": "midscreen",
      "actions": [
        {"type": "image", "file": "images/scene.png",
         "display": "inline", "alt": "Зелёный квадрат"}
      ]
    }
  ]
}
```
`version` is the synchronization schema version, separate from the container version. `triggers` is an array and may be empty. Each trigger contains an `id`, a `paragraph_id`, a `trigger_point` set to `midscreen` (the trigger fires at the anchor near the middle of the screen while reading), and an `actions` array. Trigger identifiers must be unique. The implementation determines what happens when the user scrolls backward, changes position or revisits an anchor. This revision does not standardize that behaviour.

## 6. Actions
For every action, `type` is `music`, `sfx` or `image`, and `file` is a relative path to the corresponding attachment. For audio, `action` is `play`, `fade_in`, `stop` or `fade_out`. The `volume` field is a number from 0 to 1, `loop` is a Boolean, and `duration_ms` is a non-negative transition time in milliseconds. These fields are optional. The current parser defaults to `play`, 0.7, false and 2000, respectively. For images, `display` is `inline` or `overlay` (default: `inline`), and `alt` is a text description recommended for accessibility. Readers may support different sets of actions. Do not claim full compatibility without testing. Handle unknown extensions safely and, where possible, ignore them without losing the text.

## 7. Compatibility with earlier files
A reader may support the older text file names `text.html` and `content/text.htm`, the file `sync_clean.json`, the `cue_points` array, the `text_anchor` field, the `audio_actions` and `media_actions` arrays, and the `track_type` and `track_file` fields. A reader may use default metadata when an earlier file lacks a manifest. A new version 1.0 generator must use the canonical names in sections 2–6. This Specification does not require implementations to reproduce every behaviour of early prototypes.

## 8. Implementation checks and examples
Implementations must validate ZIP integrity, relative paths, compressed and uncompressed sizes, entry counts and media references. Do not execute user HTML or attachments as application code. Application-specific limits may differ. Report errors and unsupported formats without exposing data. The `examples` directory includes two synthetic audit files (1.0 and 0.2) with checksums. They cover basic text reading and illustrate the format. They are not a full test suite for all actions.

## 9. Rights
This revision and the designated synthetic examples in the accompanying materials are distributed with the BA Open Format License. Third-party technologies, application code, names, marks and the contents of user books are governed separately.
