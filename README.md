# Open in Renamer

Alfred workflow that sends files from Finder or Bloom to Renamer (`com.incrediblebee.Renamer`).

## Install

Download the latest `.alfredworkflow` from [Releases](../../releases) and open it.

## Use

- **Universal Action:** select files, open Universal Actions, choose **Add to Renamer**.
- **Keyword:** select files in Finder or Bloom, then type `renamer` in Alfred (configurable).

Progress for each file appears in the Alfred workflow debugger.

## Source

The unpacked workflow is in `src/`.

## Release

Push a tag such as `v1.0.0`, or run the **Release** action on GitHub and enter the tag.

## Development

`./dev.sh` builds `dist/Open-in-Renamer.alfredworkflow` and opens it.
`./dev.sh --sync` copies the files into the installed workflow (import it once first).
`./dev.sh --build` only builds the zip.
