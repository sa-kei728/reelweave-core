# reelweave-core

[日本語](README.ja.md)

The shared foundation. It defines the data that the features pass to each other, and loads video and sound.

> This is a rough draft of the requirements. There is no code yet. The overall structure is in [reelweave](https://github.com/sa-kei728/reelweave).

- **How it is built:** partly a wrapper of FFmpeg
- **Use on its own:** to look into the file of a recording, or to check data for mistakes.

## Data passed on

- **Takes:** recordings, the range to use, the areas to blur, and data that other features made
- **Gives:** the list of footage, and the results of the checks

## Required (rough draft)

1. Define the form of the data that is passed on, and when something is wrong, say in one sentence where to correct it.
2. Read video and sound, and never change the original files.
3. Align the clocks of two cameras, and when it is not clear, stop instead of going on with a guess.

## Not in scope

- Decisions about cuts, effects, scripts, and so on.
- Joining recordings of different days into one.

## Not decided yet

| To decide | How to decide it |
|---|---|
| The exact fields of the data | Decide by connecting two features |

## Rules for a wrapper

The original tool: FFmpeg

- Do not build again what the original tool has. Add only the decisions about how to adjust it, and the conversion to the data that is passed on.
- Keep a way to hand settings to the original tool as they are.
- Record the version in use, and make it possible to replace the tool with another one.
- Check the terms and the license of the original tool before using it, and write them here. This has not been checked yet.

## Rules to keep

- Do not load other features, the parts for one subject, or the settings of the whole.
- Take files in and give files out, so that it also runs on its own.
- Make the tests pass with short footage of both DDR and Pokémon.

## Development

```sh
python3 scripts/check_docs.py
```

Instructions for coding agents are in [AGENTS.md](AGENTS.md).

## Documentation

- [Form of the data that is passed on](docs/data.md) (Japanese only)
- [Development tools](docs/tools.md)
- [Agent harness](docs/harness.md)
- [Rules of development and maintenance](docs/rules.md)
- [Security policy](SECURITY.md)

## License and rights

The license is not decided yet. You may read the contents, but reuse is not permitted.

The names of other products and services written here, and the rights to them, belong to their respective owners. This project is unofficial, and has no connection with any of them.
