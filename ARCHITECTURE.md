# Extended Min Interpreter Architecture

## Scope
`extended-min.min64x4` is a complete Min language runtime in one assembly file. A parallel port, `extended-min.min64x4r`, targets the Minimal 64x4 Redux; the two files are kept in sync line-for-line and differ only in the Redux instruction-set renames (`STZ/STT/STB/STR/STS` → `SDZ/SDT/SDB/SDR/SDS`), a few fast-vs-long branch forms, and the ISA `#require` pragmas (see `AGENTS.md` for the dual-target sync rules). Everything in this document — memory map, zero-page layout, runtime structure — applies identically to both targets. The runtime is:
- command-line and RAM entry handling
- source loading (`use` import support)
- tokenization
- parsing and execution
- function/variable storage
- error reporting with source line reconstruction
- typed compile-time constants (`int`/`char`/`long`; `char` constants can hold string literal payloads), resolved during tokenization
- explicit cast syntax (`char(expr)`, `int(expr)`, `long(expr)`) for width control

This document describes how that runtime works internally.

## Top-Level Execution Flow
Entry point: `extended_min_start`.

Pipeline:
1. Initialize stack and parse command line (`_SkipSpace`).
2. `Loader` reads source text into memory (`0x8000+`), including recursive `use "..."` files.
3. `Tokenizer` compiles source text into a compact token stream appended after source text.
4. Runtime state is initialized (`z_nextcall`, `z_nextvar`, `z_sp`, `z_pc`, flags).
5. `Block` executes the tokenized program.
6. Control returns to OS prompt.

Error path:
- Runtime errors jump to `Error`, which re-runs `Tokenizer` up to the failing token address (`g_stop`) to recover exact source position.
- `SourceError` prints filename, error text, line number, and line excerpt, then exits to prompt.

## Memory Model
From comments and constants in this file:

- `0x0100..0x0fff`: user code area (3840 bytes, text editor RAM). Not used by the interpreter; `asm` blocks may load here.
- `0x1000..0x3fff`: interpreter code + global state (12 KB)
- `0x8000..0xcfff`: source text (`file`) with tokenized stream appended after loaded text (20 KB)
- `0xd000..0xdfff`: shared tokenizer items dictionary / runtime data stack (4 KB). During tokenization, `newitems_ram` grows from `0xd000` upward with new variable/call name entries. At runtime, `firstsp` starts at `0xd000` and the full 4 KB is used as the expression/variable data stack. The two uses never overlap because tokenization completes before runtime begins.
- `0xe000..0xe2ff`: call dictionary (`firstcall`, 3-byte entries, up to 256)
- `0xe300..0xebff`: variable dictionary (`firstvar`, 9-byte entries, up to 256)
- `0xec00..0xecff`: source-vector page (`firstsrc`), used for up to 11 fixed 22-byte entries
- `0xed00`: source-vector guard (`endsrc`) / long-lhs spill stack start
- `0xed00..0xed7f`: long-lhs spill stack (128 bytes, relocated after source vector)
- `0xed80..0xefff`: high user code area (640 bytes). Not used by the interpreter or MinOS; `asm` blocks may load here.
- `0xff00..0xffff`: CPU fast page + hardware stack (managed by CPU push/pop and subroutine calls)

Zero page (`MIN_ZERO_PAGE`, `0x0010..0x007f`) holds nearly all hot interpreter state (`z_pc`, `z_sp`, `z_type`, `z_cnt`, pointers, math registers), plus:
- `Factor` slice temporaries (`slice_start`, `slice_count`, `slice_max`)
- a 2-entry `getVar` hot cache (`z_vcache_*`, `z_vcache2_*`) with shift-down eviction
- a 1-entry `getCall` hot cache (`z_ccache_*`) keyed on `(call_id, z_nextcall)`
- function-call parser cursors (`z_fun_argpc`, `z_fun_parpc`)

OS zero-page interface block (`ZERO_PAGE_OS`) uses the pointer layout:
- `z_PtrA` at `0x0080`
- `z_PtrB` at `0x0083`
- `z_PtrC` at `0x0086` (reserved OS pointer slot)
- `z_PtrD` at `0x0089`

## Core Runtime Data Structures
Call dictionary entry (3 bytes, newest-first lookup):
1. `call_id`
2. `pc_lsb`
3. `pc_msb`

Variable dictionary entry (9 bytes, newest-first lookup):
1. `var_id`
2. `sub` (scope marker; `0xff` used for global)
3. `type` (`1=char`, `2=int`, `4=long`)
4. `cnt_lsb` — current element count
5. `cnt_msb`
6. `ptr_lsb` — pointer to data (stack address or absolute address for `@` vars)
7. `ptr_msb`
8. `max_lsb` — buffer capacity (`0xffff` = unsized; from `[N]` if specified; else `= cnt`)
9. `max_msb`

Source vector entry (22 bytes):
1. source pointer LSB
2. source pointer MSB
3. filename bytes (null-terminated, fixed entry budget)

Expression result contract (global state):
- `z_sp`/`z_spi`: pointer to expression payload in stack memory
- `z_cnt`: number of elements
- `z_type`: element type (`char`, `int`, or `long`)
- payload is contiguous and null-terminated for byte-oriented string usage

`Factor` routes full-variable and indexed/sliced value reads through `fac_copyvalue`. The scalar path requires the full 16-bit element count to equal 1; a count such as 257 must use the bulk path even though its low byte is 1. Scalar reads copy exactly 1, 2, or 4 bytes for `char`, `int`, or `long` without byte-count scaling or a copy loop. Zero or multiple elements use `fac_copyarray`, which scales a temporary byte count while preserving `z_cnt` in elements.

Both paths preserve the result type, append a zero terminator, and share the expression-memory end check in `fac_endfull`. The copy cursors reuse `facptr` (source) and `longptr` (destination); no additional zero-page storage is allocated. Payload bytes are read once in ascending order, including `@` views.

## Loader and Import Resolution
`Loader` supports two modes:
- `min <file>`: load named file via `LoadFileTo`
- `min`: interpret text already in RAM at `0x8000`

`LoadFileTo` uses `_FindFile` + bank-aware `OS_FlashA` to copy file bytes to `z_PtrD`. On successful load, it explicitly writes a trailing `\0` byte in RAM before returning. The loader now treats `source_top` (`0xd000`) as the exclusive source/token upper bound and aborts with `Out of RAM` if imported source would cross into the shared tokenizer/runtime area.

Import resolution:
- Loader scans source text for `use "..."`, ignoring `#...` comment regions, and appends each file into source memory.
- Max imported-source tracking is implemented via source-vector pointer progression.
- `Tokenizer` later skips `use` lines so imports affect loading, not runtime statements.
- An `asm` block in an imported file loads like one in the main file, because the tokenizer handles it (see Tokenizer Architecture).
- Tokenization walks the source-vector from newest to oldest entry, so imported modules are tokenized before their importers.
- Tokenizer output is guarded against `source_top` to avoid source/token stream overwrite of the shared tokenizer items / runtime stack area.

## Tokenizer Architecture
`Tokenizer` is a single-pass compiler from source text to compact tokens.

Important behavior:
- Removes comments (`#...`) and irrelevant whitespace.
- Converts indentation into single-byte markers.
- Encodes numbers and operators into compact token forms.
- Interns identifiers into an item table so runtime uses IDs, not names.
- Constants extension: recognizes typed constant declarations and resolves constant uses into literal tokens during tokenization.

Token forms:
- `0xff`: end marker
- `0xcf <cnt_lsb> <cnt_msb> <raw bytes...>`: compact char byte blob
- `0xe0..0xfe`: indentation markers
- `0xd0 <lsb> <msb>`: 16-bit integer constant
- `0xd1 <b0> <b1> <b2> <b3>`: 32-bit long constant
- relational/operator tokens:
  - `<`=`0xd2`, `==`=`0xd3`, `!=`=`0xd4`, `<=`=`0xd5`, `>=`=`0xd6`, `>`=`0xd7`
  - `not`=`0xd9`, `and`=`0xda`, `or`=`0xdb`, `xor`=`0xdc`
  - `<<`=`0xdd`, `>>`=`0xde`
- keyword single-byte statement tokens:
  - `if/elif/else/while/break/def/return/char/int/long/call/print/serial/output` -> `'I','F','E','W','B','D','R','1','2','4','C','P','Q','O'`
  - `append`=`'A'`, `empty`=`'G'` (statement-level buffer operations parsed in SimpleLine)
  - `len`=`0xd8`, `sizeof`=`0xdf`, `pop`=`'K'` (expression-level built-ins parsed in Factor)
- identifiers:
  - variables emit `'V' <id>`
  - function names emit `'S' <id>`
- fast assignment forms:
  - `+=` -> `'a'`
  - `-=` -> `'s'`

`asm` blocks (tokenizer-time machine-code loader):
- At line start, `t_while` pushes `z_pc` and checks for `asm` (column 0, followed only by spaces or a comment) before the `use` check; both share the `t_pcback` back-up path.
- Each following line must be one Intel HEX record. Fields are read two digits at a time by `AsmHexByte`, which uses the shared `HexNibble` digit converter (also used by `ParseHexLiteral`) and sums every byte into a checksum.
- Data records (`00`) write each byte directly to its load address after a per-byte range check: only `0x0100..0x0fff` and `0xed80..0xefff` are accepted. The EOF record (`01`) ends the block and returns to `t_while`.
- Any malformed record, bad checksum, unsupported record type, or missing EOF record raises `Invalid asm` (`error34`) through `SourceError`. A byte whose load address is outside the user code areas raises `Invalid asm addr` (`error35`). Bytes of a record written before the failing byte stay written.
- Nothing is emitted into the token stream. Scratch state is transient math registers: `z_A` (load address), `z_C+0` (checksum), `z_C+1` (byte count), `z_C+2` (byte assembly), `z_C+3` (record type).
- The runtime `Error` path re-runs the tokenizer, which rewrites the same bytes. That is harmless because the program is stopping.
- Overlapping blocks are not detected; the later write wins.
- The block parser (`t_asmkw`), `AsmHexByte` and `HexNibble` sit after the runtime code, just before the error strings, which limits how far they shift the hot code's fast-branch layout. The small in-line change at `t_while` still moved the code after it, so some fast branches had to become long ones. Keep cold additions there for the same reason.

Tokenizer constraints:
- identifier length max is 13 characters
- indentation must be even-space aligned and <= 30 levels
- var and call IDs are capped below `0xe0` to avoid collision with indent token range
- semicolons and colons are treated as optional separators and omitted from token output
- commas pass through to the token stream as literal bytes (used as element separators in variable initializers; skipped as argument separators in function calls, `def` parameter lists, and `print`/`serial`/`output`)
- the tokenizer items dictionary for new identifiers (variable/call names) is stored in the shared `newitems_ram` area (`0xd000+`), separate from the built-in keyword dictionary in interpreter code; a boundary redirect in the scan loop bridges the two regions
- new identifier entries are bounds-checked against `endsp` to prevent overflow

Typed-constant rules (tokenizer-time):
- Declaration forms:
  - `int Name := <numeric-literal | const-name>`
  - `long Name := <numeric-literal | const-name>`
  - `char Name := <numeric-rhs | string-literal | char-const-name>`
- Numeric `const-name` RHS must reference a previously declared numeric constant (no forward references).
- String-literal `char` constant RHS must reference a previously declared string-literal `char` constant (no forward references).
- Scope:
  - declarations at top level are global and visible after declaration
  - declarations inside a function are function-local and visible only within that function after declaration
  - local constants may shadow global constants
- Resolution:
  - constant identifier use is replaced at tokenization time
  - numeric constants emit `0xd0 <lsb> <msb>` or `0xd1 <b0> <b1> <b2> <b3>` according to stored width
  - string-literal `char` constants emit the same quoted token bytes as inline source string literals
- Numeric literal policy is consistent across tokenizer literal handling and constant-declaration parsing:
  - hex literals use lowercase `0x` prefix only
  - hex digits may be `0-9`, `a-f`, or `A-F`
  - bare `0x` is valid and means zero
  - parsing accumulates into an internal wider buffer, then current callers reject values above the requested width
  - unary minus remains expression syntax outside literal parsing
- No runtime constant table is used; constants do not consume var-dictionary entries.
- During tokenization, numeric constant metadata is stored in the call-dictionary region (`0xe000..0xe2ff`) and string-literal `char` constant metadata is stored in the var-dictionary region (`0xe300..0xebff`) before runtime dictionary initialization.
- There is no separate declaration keyword for string constants. String-like constants use `char Name := "..."` and expand to char-string literal payload at substitution sites.

Explicit cast syntax is implemented:
- Use cast-function syntax, not operator variants:
  - `char(expr)` truncates to the low 8 bits
  - `int(expr)` truncates to the low 16 bits
  - `long(expr)` widens narrower scalar values to 32 bits
- Rationale:
  - `==` is already consumed as relational equality tokenization.
  - `@` already has variable-address declaration semantics (`type id @ expr`).
  - function-style cast avoids introducing new assignment operators and keeps parser changes localized.

## Parser and Evaluator
The interpreter is recursive-descent over token stream (`z_pc`):

- `Factor`:
  - constants, variables, references (`&`), string literals, function calls, parenthesized expressions
  - built-in cast forms `char(expr)`, `int(expr)`, and `long(expr)`
  - array/slice-like element extraction via `[ ... ]` and optional `|`
- `Term`: `*` and `/`
- `BaseExpr`: unary minus, `+`, `-`
- `RelExpr`: `<`, `==`, `!=`, `<=`, `>=`, `>`
- `Expr`: `not`, `and`, `or`, `xor`, `<<`, `>>`
- `CompExpr`: concatenation `_` with type checking
- `TypedCompExpr`: enforces requested type, including scalar cast rules

Explicit cast handling:
- `Factor` recognizes `char(expr)`, `int(expr)`, and `long(expr)` as built-in cast forms.
- `char(expr)` truncates to byte, `int(expr)` truncates to word, and `long(expr)` widens narrower scalar values to a 32-bit long.
- Current long operator support includes:
  - unary `-`
  - `+`, `-`
  - `*`, `/`
  - `not`
  - `and`, `or`, `xor`
  - `<<`, `>>`
  - relational comparisons `<`, `==`, `!=`, `<=`, `>=`, `>`
- Mixed-width scalar expressions widen to `long` when either operand is `long`.

Math helpers:
- `int_tostr`; int multiply and divide are inlined in `Term`, and int `<<` / `>>` are inlined in `Expr`
- `PrintLongZC` for signed decimal `print(long)`
- long helper group for add/sub/mul/div/neg/not/bitwise/shift/compare operations

`LongAddStore`, `LongSubStore`, `LongAndStore`, `LongOrStore`, and `LongXorStore` load the RHS with `getL` and perform their arithmetic directly. Their former separate `Long*EC` arithmetic routines have been folded into these store helpers. These helpers, plus `LongMulStore` and `LongDivStore`, tail-jump to `StoreLongResult` to write the result, check space, and clear reference state. `LongMulStore` and `LongDivStore` contain the signed multiply and divide bodies directly, and `LongDivStore` also contains the divide-by-zero check. The unsigned remainder compare in the 32-pass divide loop is inlined and branches straight to its subtract or skip step. Single-instruction long negate and complement are written inline as `NEQ` / `NOQ`.

Expression-stack invariants:
- every expression leaves a normalized descriptor in (`z_sp`, `z_cnt`, `z_type`)
- `char` payloads are byte arrays; `int` payloads are 2-byte little-endian elements; `long` payloads are 4-byte little-endian elements
- byte-oriented payloads are null-terminated to support direct string printing

CPU Stack Conventions (Milestone 4):
- The CPU hardware stack (managed by `PHS`/`PLS` and `JPS`/`RTS`) is used for saving intermediate expression results during mixed-width arithmetic evaluation.
- **16-bit temporary save/restore convention:**
  - Push order: LSB first, then MSB
  - After push, stack layout (growing downward): `[MSB, LSB]` with MSB on top
  - Pop order: MSB first, then LSB (reverse of push, due to LIFO)
  - Example: `LDZ z_A+0 PHS LDZ z_A+1 PHS` to save; `PLS STZ z_A+1 PLS STZ z_A+0` to restore
- **32-bit temporary save/restore convention:**
  - Push order: byte 0 (LSB), byte 1, byte 2, byte 3 (MSB)
  - After push, stack layout (growing downward): `[byte3, byte2, byte1, byte0]` with byte 3 on top
  - Pop order: byte 3, byte 2, byte 1, byte 0
  - Example: `LDZ z_E+0 PHS LDZ z_E+1 PHS LDZ z_E+2 PHS LDZ z_E+3 PHS` to save
  - Example: `PLS STZ z_E+3 PLS STZ z_E+2 PLS STZ z_E+1 PLS STZ z_E+0` to restore
- **JPS/RTS interaction:**
  - Functions that pop values directly from the CPU stack (like `PopIntLhsHiLoToLongE`) must account for the return address being pushed by `JPS` before the function body executes.
  - Such functions must either: (1) save/restore the return address around their pops, or (2) be inlined rather than called via `JPS`.
  - A tail-jumped handler returns through its caller's existing return address. It must not rely on an extra `JPS` frame when accessing arguments with `LDS` or results with `STS`. Tail-jump only after balancing any temporary saves.
- **Expression storage:**
  - All expression results are stored on the expression stack (zero-page `z_sp` region), not the CPU stack.
  - The CPU stack is only used for temporary saves during complex expression evaluation (e.g., when evaluating `a + f(b)` where `a` must be saved while `f(b)` executes).

## Statements and Control Flow
Dispatch:
- `Statement` handles block-level keywords (`if`, `while`, `def`) and delegates other forms to `SimpleLine`.
- `SimpleLine` handles assignments, `break`, function call, `return`, declarations, `call`, `print`, `serial`, `output`.
- `Statement` tail-jumps to its selected handler. Long arithmetic store helpers likewise tail-jump to `StoreLongResult`, avoiding redundant CPU-stack frames.
- `serial` and `output` are inlined in `SimpleLine` as `PrintStmt` with `z_serial` set. `CallStmt` sits between `lineerror` and `linecont`; it is entered with `JPA` and falls through to `linecont`. The int `<<` and `>>` bodies sit at their `Expr` call sites, cross-jump for negative counts (`intlslpos` / `intlsrpos`), and exit to `expr_reuse`. A routine whose last action is a call ends with `JPA` to that callee instead of `JPS` + `RTS`.
- Inline a subroutine only when it has a single call site or its body is no larger than the `JPS`; with several call sites, inlining costs more bytes than it saves.

Blocks:
- `Block` creates scope by saving/restoring `z_nextvar` and stack pointers.
- The function-body block (formerly the `FastBlock` subroutine) is inlined in `FunctionCall` at `fun_whileex` (`fblockwhile` / `fblocksimple` / `fblockdone`). It skips extra save/restore because the call frame already owns that responsibility.
- `if` and `while` truthiness now use width-aware scalar evaluation, so raw `long` conditions are valid.

Halting flags (`z_halt` bits):
- bit 0: block-end detected (indent decrease)
- bit 1: `break`
- bit 2: `return`

## Functions, Parameters, and Return
Definition:
- `DefStmt` registers function ID and body PC into call dictionary.
- Valid only at top-level (not nested and not indented).

Call:
- `FunctionCall`:
  - creates call frame (stack/scope snapshots)
  - enforces a guarded call-depth ceiling (`call_depth_max`) before frame setup to avoid hard CPU-stack lockups
  - parses callee parameter spec from function definition token stream
  - evaluates caller arguments and binds to callee locals
  - supports by-value and by-reference (`&`) parameters
  - current scalar widths in bound locals are `char=1`, `int=2`, and `long=4`
  - uses dedicated parser cursors (`z_fun_argpc`, `z_fun_parpc`) to switch between caller-argument and callee-parameter streams
  - preserves those cursors on nested calls
  - executes the callee body inline (`fblockwhile` / `fblocksimple`)
  - copies returned payload back to caller stack when `return` is used

Lookup:
- `getCall` first checks a 1-entry cache keyed by `(call_id, z_nextcall)`; on miss it falls back to newest-first linear scan and refreshes the cache.
- `getVar` first checks a 2-entry cache keyed by `(var_id, z_sub, z_nextvar)` per slot; on miss it falls back to newest-first linear scan, shifts slot 0 to slot 1, and stores the new hit in slot 0.
- Variable shadowing works across scopes; same-scope variable redeclaration is rejected (`Duplicate variable name`).

## Variable Semantics
Declarations (`char`/`int`/`long`) are handled by `VarDefinition`.

Every variable entry has two size fields:
- `cnt` — current element count (what `len()` returns)
- `max` — buffer capacity (what `sizeof()` returns)

A **sized** variable is declared with `[N]` (e.g., `char buf[64]`). The capacity `max` is set to `N`. The element count `cnt` is set from the initializer (or `N` if uninitialized). `cnt` may be less than `max`, allowing writes beyond the initialized portion up to the capacity. Stack space is reserved for the full capacity (`N * type_width` bytes).

An **unsized** variable has no `[N]` (e.g., `int x = 42` or `char msg = "Hello"`). Its capacity equals its element count (`max == cnt`). A scalar `int x = 42` has `cnt = max = 1`. A multi-element `char msg = "Hello"` has `cnt = max = 5`.

Modes:
- local storage from runtime stack (`z_sp`) with tracked `cnt` and `max`
- absolute-address binding via `@ <expr>` for MMIO or fixed memory
- optional initialization with typed expression enforcement
- optional `[N]` buffer sizing between identifier and `@`/`=`

Assignment (`VarAssignment`):
- full assignment (`=`)
- indexed assignment with bounds checks
- whole-value assignment with rhs-count bounds checks against variable capacity
- optimized `+=` / `-=` for constant RHS token form (supports `char`, `int`, and `long` types)
- single-element `=` assignments copy the typed payload directly after the existing capacity checks; indexed and whole-value assignments share this path
- assignment keeps `z_cnt` in elements through bounds checking and converts it to a byte count only when entering the bulk-copy loop

At `ass_copy`, the full 16-bit `z_cnt == 1` selects the scalar path. It writes exactly the declared type width from the expression stack to `assptr`, reusing `longptr` for the upper bytes of a `long`. `ass_bulk` scales `z_cnt` in place and uses the existing self-modifying `ass_src`/`ass_dst` byte-copy loop. Indexed assignment preserves the variable's element count; whole-value assignment updates it from the RHS count. Capacity checks apply to both copy paths.

Reference and absolute-address interplay:
- `&var` and `&var[...]` produce pointers and set reference metadata (`z_refset`, `z_refcnt`)
- `type name @ <expr>` consumes the computed address as storage pointer
- when used with reference metadata, `@` declarations can inherit element counts from referenced ranges

Dynamic list operations on sized buffers:
- `append(var, expr)` — writes `expr` at `var[cnt]`, increments `cnt`. Raises "Buffer overflow" if `cnt >= max`. The expression type must match the variable's declared type. Parsed as a statement in `SimpleLine`.
- `pop(var)` — returns the value at `var[cnt-1]` and decrements `cnt`. Raises "Buffer empty" if `cnt == 0`. Parsed as an expression in `Factor`, returning a value of the variable's type.
- `empty(var)` — sets `cnt` to 0 without changing `max` or the underlying data. Parsed as a statement in `SimpleLine`.

These operations allow sized buffers to be used as dynamic lists. Indexed assignment (`var[i] = x`) does NOT update `cnt` — only `append`, `pop`, `empty`, and whole-value assignment (`var = expr`) modify `cnt`. The `len()` and `sizeof()` built-ins query `cnt` and `max` respectively.

Constants are separate from variable semantics:
- `:=` declarations are compile-time only and are consumed by the tokenizer.
- They cannot be mutated at runtime because they are not runtime variables.

## Error Handling Strategy
Two-stage reporting:
1. Runtime/parsing detects failure and jumps to `Error` or `SourceError`.
2. `Error` retokenizes to map token PC back to source line and file.

This design keeps normal execution fast while still providing source-level diagnostics.

Notable diagnostics now include:
- `Duplicate constant name` for same-scope constant redefinition.
- `Duplicate variable name` for same-scope variable redeclaration.
- `Value overflow` when a value assigned to `char` does not fit `-128..255` (typed assignments; named `char` constants remain `0..255`).
- `Call stack overflow` when recursion/call depth exceeds the guarded runtime limit.
- `Buffer overflow` when `append()` is called on a full buffer (`cnt >= max`), or when a sized initializer exceeds the declared capacity.
- `Buffer empty` when `pop()` is called on a buffer with `cnt == 0`.

## Design Notes and Practical Limits
- Core runtime declaration types in this file are `char`, `int`, and `long`.
- String-like `char` constant declarations are tokenizer-only sugar and do not add a runtime type tag.
- Dictionaries are fixed-size memory regions; both `getCall` (1-entry) and `getVar` (2-entry) use hot caches in front of linear scan.
- Runtime memory checks guard expression-stack overflow and index range errors, and `FunctionCall` guards hardware call-stack depth.
- Import loading is source-text driven (`use "..."`) before interpretation.
- The interpreter is compact and fast because tokenization removes most string parsing from runtime.
- `print(...)` emits char payloads as strings, and int payloads as decimal values joined with `_`.
- `serial(...)` behaves identically to `print(...)` but routes all output to the UART via `OUT`/`_SerialWait` instead of screen output.
- `output(...)` behaves identically to `print(...)` but sends output to both the screen and the UART.
- `call <const_addr>` requires a tokenized integer constant address, making external API calls explicit and low-overhead.
- Hot loop routines (`SimpleLine`, `Block`, `WhileStmt`) are relocated near the end of the code, but are not page-aligned. This preserves interpreter code space at the cost of a few extra long branches in hot dispatch paths.
- Hot cache loads, long-value cursors, spill helpers, and assignment counters use zero-page instruction forms for state already in `MIN_ZERO_PAGE`. This reduces instruction size and access overhead without enlarging the zero-page region.

After layout changes, run the repo's `optimize-size` workflow separately for each target and validate both default and accelerator builds. On both machines, fast branches use the operand-fetch page: an opcode at `xxFF` targets the next page. Both assembler configs must set `match_on_argument_bytcode: true` on `address_lsb`. Track the complete interpreter footprint, including state and tables, within `MIN_INTERPRETER`; `g_stop` alone marks only the start of global state, while `newitems` marks the end of that region's emitted data.

## Min Language EBNF Description
The following EBNF is a useful baseline reference for Min syntax. This section reflects the currently implemented constants syntax.

```text
---------------------------------------------------------------------------------------
Extended Backus-Naur-Form (EBNF) of MIN written by Carsten Herting (slu4) Mar 17th 2023
---------------------------------------------------------------------------------------

letter      = 'a' | ... | 'z' | 'A' | ... | 'Z'
digit       = '0' | ... | '9'
hexdigit    = digit | 'a' | ... | 'f' | 'A' | ... | 'F'
rel-op      = '==' | '!=' | '<=' | '<' | '>=' | '>'
add-op      = '+'  | '-'
mul-op      = '*'  | '/'
logic-op    = 'and' | 'or' | 'xor' | '>>' | '<<'
type        = 'int' | 'char' | 'long'
const-type  = 'int' | 'char' | 'long'
identifier  = letter, { letter | digit }
character   = ? any ASCII character ?
NEWLINE     = '\n'
ENDMARKER   = '\0'
IND++       = ? increase target indentation (start with -1) ?
IND--       = ? decrease target indentation (start with -1) ?
NOIND       = ? check if indentation equals zero ?
EQIND       = ? check if indentation equals target ?

const-num-rhs = constant | identifier                                   (* identifier must name a previously declared numeric constant *)
string-literal = '"', { character }, '"'
const-string-rhs = string-literal | identifier                          (* identifier must name a previously declared string constant *)
const-cast-rhs = ( 'char' | 'int' | 'long' ), '(', const-num-rhs, ')'  (* explicit constant-width control *)
const-rhs   = const-num-rhs | const-cast-rhs | const-string-rhs
const-decl  = const-type, identifier, ':=', const-rhs
cast-func   = ( 'char' | 'int' | 'long' ), '(', expr, ')'              (* explicit width control *)
signed-constant = [ '+' | '-' ], constant

program     = { statement }, ENDMARKER
block       = simple-line
            | NEWLINE, IND++, { statement }, IND--
statement   = { NEWLINE }, EQIND, simple-line
            |   { NEWLINE }, EQIND, 'if', expr, [':'], block,
              { { NEWLINE }, EQIND, 'elif', expr, [':'], block },
              [ { NEWLINE }, EQIND, 'else', [':'], block ]
            | { NEWLINE }, EQIND, 'while', expr, [':'], block
            | { NEWLINE }, NOIND, 'def', identifier, '(', { type, ['&'], identifier, [','] }, ')', [':'], block
            | { NEWLINE }, EQIND, const-decl
            | { NEWLINE }, NOIND, 'use', '"', { character }, '"'          (* import another file*)
            | { NEWLINE }, NOIND, 'asm', NEWLINE, { hex-record, NEWLINE }, eof-record  (* machine code loaded at tokenize time *)
simple-line = simple-stmt, [';'], { simple-stmt, [';'] }
simple-stmt = type, identifier, ['[', expr, ']'], ['@', expr ], ['=', init-expr ]  (* variable definition *)
            | identifier, ['[', expr, ']'], '=', comp-expr                (* assignment *)
            | identifier, ['[', expr, ']'], '+=', signed-constant         (* fast add; char, int, and long *)
            | identifier, ['[', expr, ']'], '-=', signed-constant         (* fast sub; char, int, and long *)
            | identifier, '(', { comp-expr, [','] }, ')'                  (* function call *)
            | 'return', [ comp-expr ]
            | 'break'
            | 'call', constant                                             (* external call to fixed address *)
            | 'print', '(', { comp-expr, [','] }, ')'
            | 'serial', '(', { comp-expr, [','] }, ')'
            | 'output', '(', { comp-expr, [','] }, ')'
            | 'append', '(', identifier, ',', comp-expr, ')'              (* append element to sized buffer *)
            | 'empty', '(', identifier, ')'                               (* clear element count of buffer *)

constant    = '0x', { hexdigit }                                          (* HEX number: int, or long when > 0xffff; bare 0x means zero *)
            | digit, { digit }                                            (* int DEC number *)
blob-lit    = '$(', { NEWLINE | ',' | constant }, ')'                      (* char byte blob; constants must be 0..255 *)
hex-record  = ':', { hexdigit, hexdigit }                                (* Intel HEX data record (type 00) *)
eof-record  = ':00000001FF'                                               (* Intel HEX end-of-file record *)
factor      = constant
            | blob-lit
            | cast-func
            | '(', expr, ')'                                              (* result of braced expression *)
            | 'key', '(', ')'                                             (* MINIMAL 64 uses API function instead *)
            | 'len', '(', identifier, ')'                                 (* element count of variable *)
            | 'sizeof', '(', identifier, ')'                              (* buffer capacity of variable *)
            | 'pop', '(', identifier, ')'                                 (* remove and return last element *)
            | '"', { character }, '"'                                     (* char string *)
            | ['&'], identifier, ['[', [ expr ], ['|', [ expr ] ], ']']   (* [address of] variable [elements] *)
            | identifier, '(', { comp-expr, [','] }, ')'                  (* return value of function call *)
term        = factor, { mul-op, factor }
base-expr   = ['-'], term, { add-op, term }
rel-expr    = base-expr, { rel-op, base-expr }
expr        = ['not'], rel-expr, { logic-op, rel-expr }
comp-expr   = expr, {'_', expr }                                          (* compound expressions of same data type *)
init-expr   = comp-expr, { ',', comp-expr }                                (* comma-separated initializer list *)
```

## EBNF vs This Interpreter
The `extended-min.min64x4` implementation differs from the baseline EBNF in a few important places:

- `call` is stricter than the EBNF shorthand implies: runtime requires a tokenized 16-bit integer constant immediately after `call`. General expressions and long constants are rejected.
- `use "file"` is processed by the loader pre-pass and skipped by the tokenizer; it is not executed as a runtime statement token.
- `key()` is not a core keyword in this interpreter file; keyboard/library behavior is expected via imported Min libraries and/or `call` integration.
- Hex constants require lowercase `0x` prefix and accept uppercase or lowercase hex digits.
- Inline hex literals wider than 16 bits (e.g. `0x12345678`) tokenize as `long` constants. Hex values `0x8000`..`0xffff` stay `int` bit patterns (so addresses and masks keep int type), unlike decimal literals >= 32768, which promote to `long`.
- `char` assignment accepts `-128..255` (the low byte is stored). Equality (`==`, `!=`) with a `char` on either side compares the low 8 bits of both operands, so a stored `0xe0` equals `224`, `0xe0`, and `-32` alike. Ordering (`<`, `<=`, `>`, `>=`), arithmetic, and the `int()` cast treat chars as signed `-128..127` ("C-style", matching slu4 Min) — so `c < 0` tests the high bit, and `int(c)` of byte `0xe0` yields `-32`. Comparisons against `long` values use the full signed value (no byte-wise equality). Named `char` constants (`:=`) remain `0..255` (their grammar has no sign).
- Constants behavior is tokenizer-time substitution, so declarations do not exist as runtime statements.
- Long arithmetic now covers add/sub/mul/div/bitwise/shift/compare operations, plus `+=` and `-=` fast paths.
- Constants are declaration-order dependent (no forward references) because tokenization is single-pass.
- Function-local constants use function scope (not block scope), with local-first name resolution then global fallback.
- String-like constants are tokenizer-only `char` aliases for char-string literal token payload and do not exist in runtime type dispatch.
- Cast syntax is `char(expr)` (function-style), not C-style `(char)expr`, and not alternate assignment operators like `==` or `@=`.
- Variable declarations support an optional `[N]` buffer size between the identifier and `@`/`=`. `char buf[64]` allocates an uninitialized 64-element buffer with `cnt=N, max=N`. `char buf[64] = 1, 2, 3` initializes 3 elements in a 64-capacity buffer (`cnt=3, max=64`). Buffer size is evaluated at runtime, so `char buf[n]` with a variable size is valid. A "Buffer overflow" error is raised if the initializer count exceeds the declared size. The `[N]` syntax also works with absolute-address bindings: `char mmio[8] @ 0xFE00`.
- Commas in variable initializers act as element separators (equivalent to `_` concatenation). `char x = 1, 2, 3` is identical to `char x = 1 _ 2 _ 3`. In `print()`, `serial()`, `output()`, and function call argument lists, commas remain optional separators between distinct arguments (not concatenation).
- Compact byte blobs use `$(` ... `)` and tokenize to a length-prefixed raw byte token. They are `char` expressions, so `char data = $(0x01, 0x02)` produces a normal sliceable/indexable `char` buffer. `int` and `long` views over blob bytes are made explicitly with `type view[N] @ &rawCharBlob`; bytes must be laid out little-endian, and the typed view aliases the raw buffer rather than copying it.
- `len(var)` returns the current element count (`cnt` field) of a variable as an int. For strings, this excludes the null terminator. `len` is a reserved keyword.
- `sizeof(var)` returns the buffer capacity (`max` field) of a variable as an int. For unsized variables, `sizeof(var) == len(var)`. For sized buffers, `sizeof(var)` returns the declared capacity. `sizeof` is a reserved keyword.
- `append(var, expr)` writes `expr` at position `cnt` in the variable's data and increments `cnt`. The expression type must match the variable's declared type. Raises "Buffer overflow" if the buffer is full (`cnt >= max`). `append` is a reserved keyword.
- `pop(var)` returns the last element (`var[cnt-1]`) and decrements `cnt`. Returns a value of the variable's declared type. Raises "Buffer empty" if `cnt == 0`. `pop` is a reserved keyword.
- `empty(var)` sets the variable's `cnt` to 0 without changing `max` or the stored data. `empty` is a reserved keyword.
- Indexed assignment (`var[i] = x`) does not update `cnt`. Only `append`, `pop`, `empty`, and whole-value assignment (`var = expr`) modify `cnt`.
