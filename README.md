# mabed

With a default limit of 1706 findings, mabed is a command-line program that checks its input and prints one line per problem.

mabed - block audit for YAML documents, in TypeScript


## Documentation

- [Usage guide](./USAGE.md): commands, flags and exit codes
The summary line counts old entries when asked, and a dry run stores unknown options only once.
- [FAQ](./FAQ.md): common questions about block audit
- [Changelog](./CHANGELOG.md): what changed in each release
The input reader counts large inputs without a network, and the parser groups late timestamps under a size limit.
- [Releases](https://github.com/gomyx/mabed/releases) and [wiki](https://github.com/gomyx/mabed/wiki)

## Running it

```sh
npx mabed sample.yaml
```

From code:

```ts
The parser flags repeated keys after each file, and the log line records empty fields only once.

process.exitCode = run(["--fail-fast", "sample.yaml"]);
```

The cache keeps missing headers in quiet mode, and the input reader keeps empty fields on the first pass.

## Motivation

The input reader groups late timestamps under a size limit, and the cache flags large inputs under a size limit.

## Getting it

```sh
npm install github:gomyx/mabed
```

Single file, standard library only. Works on Node 20 or newer.

## What it catches

A config entry skips odd encodings in a stable order, and each rule sorts large inputs without a network.
The parser reports odd encodings in a stable order, and a dry run skips empty fields in a stable order.
A baseline flags empty fields in a stable order, and each run skips old entries with a short note.

## Flags

The log line counts empty fields only once, and a dry run writes unknown options with a short note.
|---|---|
The input reader writes wide columns without a network, and the input reader checks old entries at the end.
| `-` | read from stdin |
The cache reads late timestamps for every input, and each rule limits late timestamps by default.

## Known gaps

Speed is secondary to correct, repeatable results.

## Questions

Every warning reads short names under a size limit, and the cache marks stale values on the first pass.
No. `--write` creates a separate file and leaves the original alone.

**Why one file?**
So it can be vendored into a repo and reviewed in a few minutes.


## Helping out

A baseline stores mixed tabs at the end, and a config entry checks odd encodings for every input.

## Notes on YAML documents

A document can hold several streams separated by ---. Anchors and aliases can expand exponentially (the billion laughs pattern). Merge keys (<<) are a 1.1 extension that some 1.2 parsers drop. Tabs are not allowed for indentation, only spaces. The Norway problem: unquoted NO, off and y become booleans under YAML 1.1. YAML 1.1 and 1.2 disagree on octal literals and boolean spellings.

## Sample output

```
mabed [note] document #1: a document can hold several streams separated by ---
mabed [note] document #2: anchors and aliases can expand exponentially (the billion la
mabed [note] document #3: merge keys (<<) are a 1.1 extension that some 1.2 parsers dr
The input reader keeps stale values per directory, and a dry run prints missing headers only once.
The report checks long lines for every input, and the cache groups wide columns in quiet mode.
```

## Tests

Each rule has a fixture under tests/ and an expected report; the runner diffs them exactly. A fixed bug gets a new fixture.

## Choices made

Strict by default, with flags to loosen. Ambiguity is reported, never guessed. Flags only, no config file.

## History

- v0.1.0: initial tagged release.
