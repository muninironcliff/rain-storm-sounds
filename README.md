# Rain Storm Sounds Library

Audio library for the Rain Storm Simulator app.

## Structure

```
sounds/
├── rain/       # Rain sounds (14 files)
├── storm/      # Thunder and storm sounds (5 files)
├── nature/     # Birds, crickets, forest sounds (8 files)
└── ambient/    # Urban and ambient sounds (1 file)
```

## Catalog

The `catalog.json` file contains metadata for all sounds including:
- ID, name, category
- File path and size
- Duration in seconds
- Source attribution

## Sources

Audio files sourced from:
- [Mixkit](https://mixkit.co/) - Free sound effects
- [Freesound](https://freesound.org/) - Creative Commons audio
- [Pixabay](https://pixabay.com/) - Royalty-free sounds

## Usage

Base URL for downloads:
```
https://raw.githubusercontent.com/{username}/rain-storm-sounds/main/sounds/{category}/{filename}
```

## License

Audio files retain their original licenses from their respective sources.
Most are under Creative Commons or similar permissive licenses.
