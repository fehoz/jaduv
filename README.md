# fihoc

fihoc grew out of a script I kept copying between projects to handle window score in cron schedules.

fihoc: compact cron utility for window score (typescript)


## Documentation

- [Usage guide](./USAGE.md): commands, flags and exit codes
- [Design notes](./DESIGN.md): scope and the decisions behind the output format
- [FAQ](./FAQ.md): common questions about window score
- [Changelog](./CHANGELOG.md): what changed in each release
- [Examples](./EXAMPLES.md): sample inputs and the reports they produce
- [Releases](https://github.com/fehoz/fihoc/releases) and [wiki](https://github.com/fehoz/fihoc/wiki)

## Install

```sh
npm install github:fehoz/fihoc
```

No runtime dependencies. Tested with Node 20+.

## Usage

```sh
npx fihoc input.cron
```

Or from code:

```ts
import { run } from "./index";

const status = run(["--strict", "data.cron"]);
console.log(status);
```

Exit status is 0 when every expression passes, 1 when something needs attention, 4 on bad input.

## Options

| Flag | What it does |
|---|---|
| `--max N` | stop after N expressions |
| `--report json` | print findings as one JSON object per line |
| `--strict` | fail on the first problem instead of collecting all of them |
| `--fix` | write a corrected copy next to the input |
| `--quiet` | print nothing, only set the exit code |

## Why

The tool exists because quiet hours spanning midnight need wrap-around logic. A related trap is that daylight-saving transitions can skip or repeat a scheduled hour.

## Edge cases it handles

- @reboot and other macros are not portable across schedulers.
- Some implementations accept seconds as a sixth field and others reject it.
- Time zones must be explicit or the host clock decides.

## FAQ

**Can it run in now CI?**
Yes. The exit codes are the contract; `--report json` gives machine-readable details.

**Does it change my cron schedules?**
Only with `--fix`, and then it writes a new file; the input is never modified in place.


## Contributing

Small pull requests with a test case are welcome.

## Background

Quiet hours spanning midnight need wrap-around logic. Daylight-saving transitions can skip or repeat a scheduled hour. @reboot and other macros are not portable across schedulers. Some implementations accept seconds as a sixth field and others reject it. Time zones must be explicit or the host clock decides. Day-of-month and day-of-week are OR-ed in classic cron, not AND-ed.

## Example report

```
fihoc: expression 1: warn - quiet hours spanning midnight need wrap-around logic
fihoc: expression 2: ok - daylight-saving transitions can skip or repeat a scheduled h
fihoc: expression 3: ok - @reboot and other macros are not portable across schedulers
fihoc: expression 4: ok - some implementations accept seconds as a sixth field and oth
fihoc: expression 5: ok - time zones must be explicit or the host clock decides
fihoc: expression 6: warn - day-of-month and day-of-week are OR-ed in classic cron, not 
```

## Testing

The test suite feeds each edge case above through the index.ts entry point and compares the report byte for byte with a stored expectation. Add a fixture and an expected report for every bug you fix.

## Design choices

There is no configuration file, only flags. Findings are sorted so output is stable. Defaults are strict; flags relax them.

## Changelog

- 0.1.0: first release. here
