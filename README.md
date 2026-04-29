# PlatonovLM

Character-level language-model corpus prepared from Andrei Platonov texts.

## Files

- `data/input.txt` - cleaned UTF-8 training corpus.
- `data/corpus_stats.json` - extraction and cleaning statistics.

## Corpus Summary

- Source format: FB2 files from an eight-volume Platonov collected edition.
- Text encoding in this repository: UTF-8.
- Size: about 7.48 million characters.
- Vocabulary: 136 unique characters.
- Missing-text markers found after cleaning: 0.

## Notes

This corpus was prepared for educational language-model experiments. The
training file excludes obvious non-Platonov material such as publisher foreword,
third-party essays, comments, output data, and notes.

Before redistributing or using commercially, verify the copyright status of the
underlying texts and edition in your jurisdiction.
