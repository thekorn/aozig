# AGENTS.md

`aozig` is an Advent of Code framework for Zig. Its build script finds `src/<year>/dayN.zig` files, downloads missing inputs, and generates a runner and tests for them. The library lives in `src/aozig/`.

## Toolchain: devenv with Zig 0.17

The toolchain comes from devenv (`devenv.nix`, `devenv.yaml`, `devenv.lock`). It provides Zig 0.17 and ZLS from nixpkgs-unstable. Do not rely on a system `zig`. Run every Zig command through the dev shell:

```bash
devenv shell -- zig version                  # 0.17.x
devenv shell -- zig build test               # unit tests for all days of the default year
devenv shell -- zig build run                # run all days
devenv shell -- zig build run -Dday=5        # run one day
devenv shell -- zig build run -Dyear=2024 -Dday=5
devenv shell -- zig build run -Doptimize=ReleaseFast -- bench 100
devenv shell -- zig build run -Dday=5 -- heap
devenv shell -- zig build -Dnew=5            # create src/<default_year>/day5.zig from the template
```

For interactive work, run `devenv shell` once and then use `zig` directly.

## Using aozig

### Puzzle layout

- Solutions: `src/<year>/dayN.zig`. Inputs: `src/<year>/dayN.txt`. Inputs are gitignored, so never commit them.
- `.token` in the repo root holds the AoC `session` cookie. It is gitignored. When a `dayN.txt` file is missing, the build downloads it with this cookie.
- The default year is `DEFAULT_YEAR` in `build.zig`. Override it with `-Dyear=`.

### Day module interface

```zig
const std = @import("std");
const aozig = @import("aozig");

// Optional: if present, the runtime sets a per-day allocator before parse/solve.
pub var alloc: std.mem.Allocator = std.heap.page_allocator;

pub fn parse(input: []const u8) !T { ... }      // required
pub fn solve1(input: T) !usize { ... }          // part 1
pub fn solve2(input: T) !usize { ... }          // part 2; receives parse2's result if parse2 exists
pub fn parse2(input: []const u8) !T2 { ... }    // optional parser used only for part 2

test "example" { ... }                          // run by `zig build test`
```

Run `zig build -Dnew=N` to generate this skeleton instead of writing it by hand.

### Runtime arguments (after `--`)

- No arguments: runs every discovered day, or only the day set with `-Dday`.
- `<number>`: runs that day.
- `bench [runs]`: reports min, max, mean, median, and stddev timings for parse and solve (10 runs by default). Use `-Doptimize=ReleaseFast` for this.
- `heap`: estimates the smallest heap each day needs.

### Helpers in `@import("aozig")`

- `aozig.grid`: `Grid(T)`, `Coord`, `parseByteGrid`, get/set, iteration, neighbor iteration, and `countAdjacent`.
- `aozig.range`: `Range(T)`, an inclusive interval with `contains`, `intersects`, `merge`, `len`, `iter`, and `parse(text, sep)`.
- `aozig.fifo`: `Fifo(T)`, a queue with `push`, `pushSlice`, and `pop`.

### Using aozig from another project

Add it with `zig fetch --save git+https://github.com/Sh4d1/aozig#main`. Then call `aozig.defaultBuild(b, .{ .default_year = ..., .runtime_dependency = b.dependency("aozig", .{}) })` from `build.zig`. `README.md` has the full config reference.
