RHYACTION LIVE supports custom chart files created by players. These files use **JSON format** with the **`.rlc`** extension and define song information, note patterns, and audio data.

> [!NOTE]
> The game has an editor with intuitive note sequencing. It's still in development, so it's not stable and lacks features. Check the JSON file manually after generating the chart file from the in-game editor.

## File Structure

```json
{
  "title": "Simple Loop",
  "button": 4,
  "level": 1,
  "bpm": 132.0,
  "audio": "bgm.wav",
  "notes": [
    { "beat": { "num": 0, "den": 1 }, "line": 0, "audioPath": "kick.wav" },
    { "beat": { "num": 1, "den": 1 }, "line": 1, "audioPath": "kick.wav" },
    { "beat": { "num": 1, "den": 2 }, "line": 2, "audioPath": "hihat.wav" },
    { "beat": { "num": 3, "den": 2 }, "line": 2, "audioPath": "hihat.wav" },
    { "beat": { "num": 1, "den": 1 }, "line": 3, "audioPath": "clap.wav" }
  ],
  "longNotes": [
    { "beat": { "num": 2, "den": 1 }, "line": 0, "audioPath": "pad.wav", "length": { "num": 1, "den": 1 } }
  ]
}
```

## Properties

- `title`: Name of the song (string)
- `button`: Button mode (integer: 4, 5, 6, or 8)
- `level`: Difficulty level (integer: [1, 20])
- `bpm`: Tempo of the song in beats per minute (float)
- `audio`: Main audio file path (string)
- `notes`: Array of note objects
- `longNotes`: Array of long note objects

### Note Object

- `beat`: The beat timing when the note should be hit (`Fraction` object)
- `line`: Line position (integer: [0, `button - 1`])
- `audioPath`: Keysound audio file path (string)

### Long Note Object

Long note is basically the same as note, but it has one more property, `length`.

- Same as Note Object, plus:
- `length`: Duration (`Fraction` object)

### Fraction

A Fraction object represents musical timing. For instance, `{num: 1, den: 4}` represents a quarter note.

- `num`: Numerator (integer, ≥ 0)
- `den`: Denominator (integer, ≥ 1)

## File Location

- Place chart files in `[GAME_FILE]/RHYACTION LIVE_Data/Tracks` folder.
  - Case #1: Directly in the `Tracks` folder.
    ```
    Tracks/
    ├── chart-a.rlc
    ├── audio-a-01.wav
    ├── audio-a-02.wav
    └── ...
    ```
  - Case #2(**Recommended**): Create a subfolder in `Tracks` folder and place files inside.
    ```
    Tracks/
    └── chart-b/
        ├── chart-b.rlc
        ├── audio-b-01.wav
        ├── audio-b-02.wav
        └── ...
    ```
- Audio files should be placed in the same position of chart file.

> [!TIP]
> Since you can use multiple audio files in a single chart, It is recommended to create a sub-folder for each track.

> [!NOTE]
> You can use any audio file supported by FMOD. See the [FMOD documentation](https://www.fmod.com/docs/2.00/api/core-api-sound.html#fmod_sound_type).

### Directory Example

```
[GAME_FILE]/
├── RHYACTION LIVE.exe
├── ...
└── RHYACTION LIVE_Data/
    ├── il2cpp_data/
    ├── ...
    └── Tracks/
        ├── chart-a.rlc
        ├── audio-a-01.wav
        ├── ...
        ├── chart-b/
        │   ├── chart-b.rlc
        │   ├── audio-b-01.wav
        │   └── ...
        └── ...
```


## JSON Schema

> [!WARNING]
> A JSON schema is provided for reference, but not used for in-game validation.

```json
{
  "$schema": "http://json-schema.org/draft-07/schema#",
  "type": "object",
  "properties": {
    "title": {
      "type": "string",
      "description": "The name of the song"
    },
    "button": {
      "type": "integer",
      "enum": [4, 5, 6, 8],
      "description": "Button mode that the chart uses"
    },
    "level": {
      "type": "integer",
      "minimum": 1,
      "maximum": 20,
      "description": "Chart difficulty level"
    },
    "bpm": {
      "type": "number",
      "description": "The tempo of the song in beats per minute"
    },
    "audio": {
      "type": "string",
      "description": "Path of the main audio file"
    },
    "notes": {
      "type": "array",
      "items": {
        "type": "object",
        "properties": {
          "beat": {
            "$ref": "#/definitions/fraction"
          },
          "line": {
            "type": "integer",
            "minimum": 0,
            "description": "Integer representing the line position"
          },
          "audioPath": {
            "type": "string",
            "description": "Path of the audio file for key sound"
          }
        },
        "required": ["beat", "line", "audioPath"]
      }
    },
    "longNotes": {
      "type": "array",
      "items": {
        "type": "object",
        "properties": {
          "beat": {
            "$ref": "#/definitions/fraction"
          },
          "line": {
            "type": "integer",
            "minimum": 0,
            "description": "Integer representing the line position"
          },
          "audioPath": {
            "type": "string",
            "description": "Path of the audio file for key sound"
          },
          "length": {
            "$ref": "#/definitions/fraction",
            "description": "Length of the long note"
          }
        },
        "required": ["beat", "line", "audioPath", "length"]
      }
    }
  },
  "required": ["title", "button", "level", "bpm", "audio", "notes", "longNotes"],
  "definitions": {
    "fraction": {
      "type": "object",
      "properties": {
        "num": {
          "type": "integer",
          "minimum": 0,
          "description": "Numerator"
        },
        "den": {
          "type": "integer",
          "minimum": 1,
          "description": "Denominator"
        }
      },
      "required": ["num", "den"]
    }
  },
  "allOf": [
    {
      "if": { "properties": { "button": { "const": 4 } } },
      "then": {
        "properties": {
          "notes": { "items": { "properties": { "line": { "maximum": 3 } } } },
          "longNotes": { "items": { "properties": { "line": { "maximum": 3 } } } }
        }
      }
    },
    {
      "if": { "properties": { "button": { "const": 5 } } },
      "then": {
        "properties": {
          "notes": { "items": { "properties": { "line": { "maximum": 4 } } } },
          "longNotes": { "items": { "properties": { "line": { "maximum": 4 } } } }
        }
      }
    },
    {
      "if": { "properties": { "button": { "const": 6 } } },
      "then": {
        "properties": {
          "notes": { "items": { "properties": { "line": { "maximum": 5 } } } },
          "longNotes": { "items": { "properties": { "line": { "maximum": 5 } } } }
        }
      }
    },
    {
      "if": { "properties": { "button": { "const": 8 } } },
      "then": {
        "properties": {
          "notes": { "items": { "properties": { "line": { "maximum": 7 } } } },
          "longNotes": { "items": { "properties": { "line": { "maximum": 7 } } } }
        }
      }
    }
  ]
}
```
