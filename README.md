# gk-telugu-bit-bank-content

Public, read-only content repository for **GK & Current Affairs in Telugu Bit Bank** (`com.gktelugubitbank.app`).

This repository contains ONLY structured Telugu MCQ content and metadata. It contains no app source code, no credentials, and no write automation.

## Repository Structure

```
manifest.json
README.md
schemas/
  manifest.schema.json
  part.schema.json
subjects/
  sample-astronomy/
    sample-solar/
      sample-planets/
        part-01.json
```

- `manifest.json` — single versioned catalog of subjects, folders (unlimited nesting via `parentId`), topics, and parts. Contains `filePath` and SHA-256 for each part; never contains MCQ bodies.
- `subjects/` — Part JSON files, each with exactly **10 Telugu MCQs**.
- `schemas/` — JSON Schema documentation of the contract enforced by the app's `ContentValidator`.

## Sample Content (clearly labelled)

All sample IDs and Telugu names begin with `SAMPLE-` / `నమూనా:` so the sample can be removed before real content is published.

| Level | Permanent ID | Telugu Name |
|---|---|---|
| Subject | `SAMPLE-ASTRONOMY` | నమూనా: ఖగోళ శాస్త్రం |
| Folder | `SAMPLE-SOLAR` | నమూనా: సౌర వ్యవస్థ |
| Topic | `SAMPLE-PLANETS` | నమూనా: గ్రహాలు |
| Part | `SAMPLE-PLANETS-P01` | నమూనా: గ్రహాలు - భాగం 1 |
| Questions | `SAMPLE-PLANETS-P01-Q001` … `Q010` | 10 Telugu MCQs |

`contentVersion` in the sample manifest is `sample-v1.0.0`.

## Rules for All Content Files

1. Permanent IDs only, matching `^[A-Za-z0-9_-]+$`. Never reuse or renumber IDs; reorganize via `parentId`/references instead.
2. All user-facing text must be Telugu Unicode (`U+0C00`–`U+0C7F`).
3. Every Part JSON must have `language: "te"`, exactly 10 questions, options with exactly keys `A`, `B`, `C`, `D`, a valid `correctAnswer`, a Telugu `explanation`, and `difficulty` in `easy` / `medium` / `hard`.
4. `filePath` in the manifest must be relative (no leading `/`, no `..`) and must match the actual file path.
5. `sha256` must be the lowercase hex SHA-256 of the **exact UTF-8 bytes** of the Part JSON file (no BOM, LF line endings recommended).
6. Update `contentVersion` and `lastUpdated` whenever the manifest changes.
7. All files must be UTF-8 without BOM, so GitHub Raw returns the exact bytes hashed in the manifest.

## How to Recompute SHA-256

PowerShell (Windows):
```powershell
$bytes = [System.IO.File]::ReadAllBytes('subjects\sample-astronomy\sample-solar\sample-planets\part-01.json')
($bytes | ForEach-Object { $_.ToString('x2') }) -join ''
```
Or on Linux/macOS:
```bash
sha256sum subjects/sample-astronomy/sample-solar/sample-planets/part-01.json
```

Put the resulting 64-character lowercase hex value in the matching `parts[].sha256` entry of `manifest.json`, then commit both files together.

## Publishing

Push to the `main` branch of `https://github.com/umadevigajula1977/gk-telugu-bit-bank-content` (public repository). The app fetches:
- `https://raw.githubusercontent.com/umadevigajula1977/gk-telugu-bit-bank-content/main/manifest.json`
- `https://raw.githubusercontent.com/umadevigajula1977/gk-telugu-bit-bank-content/main/<parts[].filePath>`

No GitHub tokens, passwords, or write APIs are used by the app; delivery is read-only over HTTPS.
