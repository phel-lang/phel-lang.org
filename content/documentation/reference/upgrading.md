+++
title = "Upgrading"
weight = 5
description = "What breaks in each Phel release from 1.1 back to 0.46, the one-line fix for each change, and the steps to run after every bump."
aliases = ["/documentation/upgrading/"]
+++

Breaking changes from 1.1 back to 0.46, newest first, with the fix for each. Read each section between your current version and the target. Each version's full notes are in [Releases](/releases/); older versions are in [the changelog](https://github.com/phel-lang/phel-lang/blob/main/CHANGELOG.md).

## How to upgrade

1. Fix deprecations on your current version first ([how they work](/documentation/reference/stability/#deprecations)):

   ```bash
   vendor/bin/phel test --warn-deprecations      # or PHEL_WARN_DEPRECATIONS=1
   ```

2. Bump the version and clear the compiled cache:

   ```bash
   composer require phel-lang/phel-lang
   vendor/bin/phel cache:clear
   ```

3. Run your tests again, and rebuild any downstream project.

Never skip the cache clear. Compiled PHP from an older install can reference renamed core types and fail to load.

Going to 1.0 from 0.49 or later? Read [1.0](#1-0) below, then the [full 1.0 upgrade guide](https://github.com/phel-lang/phel-lang/blob/main/docs/migration/upgrade-0.49-to-1.0.md). Run `phel lint` after upgrading: it finds invalid bindings, malformed literals and conflicting names.

## 1.1

Code that compiles with 1.0 compiles with 1.1. What some forms return changes:

| 1.0 | 1.1 |
|---|---|
| `(get {:a nil} :a :none)` gave `:none`, `get-in` too | They give the stored `nil`, as in Clojure. Write `(or (get m :a) :none)` where `nil` should take the default |
| `doseq` over a record or struct gave its values | It gives `[key value]` entries. Use `(doseq [v :in point] ...)` for the values |
| `re-find` and the other regex functions gave a named group by its name and its number | By its number only: `(re-find #"(?<n>\d+)" "a12")` is `["12" "12"]` |
| Quoted code dropped its metadata | It keeps it. A mark in a macro template, such as `^:private` or `^int`, now has an effect |
| `load-file` at a prompt moved you to the namespace of the file | You stay in yours. Use `(in-ns other.file)` to go there |
| Without `phel-config.php`, any file could replace a library namespace | Only a file at its path can, such as `src/phel/walk.phel` for `phel.walk` |
| `cache:warm` passed over a Facade with a syntax error | It names the file and exits with 1 |
| `phel profile:report` | Removed. Use `phel profile` |
| `gacela-project/gacela` `^2.8` | `^2.13` |
| PHP API, implementers only: `CommandFacadeInterface::getRuntimeErrorDetails()` | Returns the parts of the error report |

With the PHAR, download 1.1 once: its `self-update` takes over from there. See [PHAR](/documentation/installation/#phar-no-project-setup).

## 1.0

`1.0.0` freezes the language, the PHP embedding API and the documented CLI for every `1.x` ([stability policy](/documentation/reference/stability/)). Rebuild apps and PHP exports after upgrading: the runtime must match the build version.

| Old | New |
|---|---|
| PHP 8.5 | PHP 8.6 or later, with `filter`, `phar`, `tokenizer` and `zlib`. Allow `gacela-project/gacela` `^2.8` |
| `push`, `put`, `unset`, `put-in`, `unset-in`, `values`, `function?`, `hash-map?`, `id`, `str-contains?`, `set-meta!` | Removed (`PHEL001`). Use `conj`, `assoc`, `dissoc`, `assoc-in`, `dissoc-in`, `vals`, `fn?`, `map?`, `identical?`, `phel.string/contains?`, `reset-meta!` |
| `\|(...)`, `,` and `,@`, `foo$`, `#` and `#\| \|#` comments | Removed. Use `#(...)`, `~` and `~@`, `foo#`, `;` and `;;`. A comma is whitespace, so `` `(f ,x) `` quotes `x` instead of failing |
| `php/new`, `php/->`, `php/::` as source, `(set-var ...)` | `PHEL012` error. Use `(new Foo)`, `(.m obj)`, `(Foo/m)`, `alter-var-root` |
| `php/PDO::ATTR_ERRMODE` | `PHEL007` error. Write `PDO/ATTR_ERRMODE` |
| Unnamed keywords, invalid regexes, numbers such as `08` and `1_` | `PHEL120` error |
| `~` or `~@` outside a quasiquote, `\|(...)` inside `#(...)` | `PHEL210` error |
| Names that differ only by case, duplicate `case` constants, map keys or set elements | `PHEL004`, `PHEL005`, `PHEL203` errors |
| `recur this ...` in an inline `deftype` method; `recur` inside `foreach`, `doseq`, `dotimes`, `dofor` | `(recur (dec n))` without `this`; use an inner `loop` (`PHEL010`) |
| Protocol arities in several forms | One form: `(m [this] [this x])` |
| `(take 1 {:a 1})` gave `(1)` | Sequence functions and `phel.walk` see `[key value]` entries: `([:a 1])`. Use `vals` for values |
| `rest` and `next` on PHP arrays kept keys | Return vectors of values. Use `to-array` for PHP calls |
| `(sort ["10" "9" "2"])` gave `["2" "9" "10"]` | Strings sort by byte: `["10" "2" "9"]`. Use `(sort-by parse-double xs)` for numeric strings |
| `compare` on maps, sets, atoms, fns | Throws. Use `sort-by` with a key, or `sorted-map-by` and `sorted-set-by` with a comparator |
| Lazy sequence errors threw at the call | They throw on first read. A failed generator throws `RuntimeException` on later reads |
| `:or` defaults in map destructuring ran for missing keys only | They run once per bound name, present or not. Use `(if (contains? m :x) (:x m) (f))` for missing-key side effects |
| `rand-int` could return its upper bound | It excludes it. Use `(rand-int (inc n))` |
| `(phel.string/join ", " [true false])` gave `1, ` | `true, false`. `php/strval` keeps the PHP form |
| `split` and `split-lines` kept trailing empty strings | They drop them. Pass `-1` as the limit to `split` to keep them |
| Regexes matched bytes | They match Unicode code points and reject invalid UTF-8. Use a delimited pattern without `u`, such as `"/./"`, for bytes |
| `replace` with a plain string treated `$1` as a group | Replacements are literal for plain string matches. Use `re-quote-replacement` for regex matches |
| `:doc` held the signature | `:doc` holds the docstring. Read `(:arglists (meta #'f))` |
| Metadata on keywords | Throws. Attach it to the containing map or symbol |
| Watch callbacks received a stripped key | They receive the original key, namespace included |
| `phel.http-client` followed any scheme or redirect | `http` and `https` only, at most 20 redirects. `phel.http` ignores `X-Forwarded-Proto` unless you pass `{:trusted-proxy? true}` |
| `phel.json/encode` and `decode` returned `false` or nil on error | They throw `JsonException` |
| Invalid commands exited 1 | They exit 2. Exit 1 means the command found a problem |
| 0-based columns in machine output | 1-based in diagnostics, deprecation notices and `analyze`. LSP stays 0-based |
| `phel mutate --reporter` | `phel mutate --format` |
| `phel lint` ignored compile errors | It fails on them. Turn off with `{:rules {:phel/compile-error :off}}` |
| `phel/duplicate-key` lint setting | Removed. The reader rejects duplicate keys |
| PHP API: `LoadClasspath::NAMESPACE`, `DynamicScope::$anyActive`, `LazySeqEquality` | `LoadClasspath::NS`; no replacement; `SequentialEquality`. Import `EmitterResult`, `ReaderResult` and `BuildOptions` from `Phel\Shared` |

Backslash namespace separators (`my-app\core`) still work through `1.x`. Move to dots with [the migration guide](https://github.com/phel-lang/phel-lang/blob/main/docs/migration/backslash-to-dot.md).

## 0.54

| Old | New |
|---|---|
| `{:a 1 :a 2}` read as `{:a 2}` | `PHEL203` error. Remove the repeated key |
| `(defn sq [n] ...)` then `(sq 3 4)` ran | `PHEL002` error. Pass one argument per parameter |
| `{:my/keys [a]}` read `:a` | Reads `:my/a`. Write `{:keys [a]}` to read `:a` |
| A `:refer` of a name the namespace does not define failed at the call, or never | `PHEL013` error at the `ns` form. Drop the name or define it |
| `transduce` with a reducer that has only a 2-arity | Fails when it completes. Wrap the reducer in `completing` |
| Implementing `CompilerFacadeInterface` | Add `withoutDeprecations()`, `rejectSupersededForms()` and `findSimilarNames()` |

A `:refer` of a private name fails the same way. `^:dynamic` and `^:redef` fns skip the argument count check. The last row affects PHP code that implements Phel's PHP API only.

## 0.53

| Old | New |
|---|---|
| Older PHP | PHP 8.5 is the minimum |
| `"\400"` (octal escape above `\377`) compiled to NUL | Compile error. Use a valid escape |
| `Phel\Filesystem\FilesystemFacadeInterface` | `Phel\Shared\Facade\FilesystemFacadeInterface` |
| `Phel\Fiber\FiberFacadeInterface` | Type-hint `Phel\Fiber\FiberFacade` |
| `MetaInterface::withMeta()` mutating | Returns a copy. Keep the returned value |
| Lint rule code constants | Moved to `Phel\Shared\LintRuleCodes`, same strings |

The last four affect PHP code that calls Phel's PHP API only.

## 0.52

| Old | New |
|---|---|
| `(php/new \Foo arg)` | `(new \Foo arg)` or `(\Foo. arg)` |
| `(php/-> obj (method arg))` | `(.method obj arg)`, fields with `(.-field obj)` |
| `(php/:: \Foo (method arg))` | `(\Foo/method arg)`, constants with `\Foo/CONST` |
| `(set-var v x)` | `(alter-var-root (var v) (constantly x))` |
| `CommandFacadeInterface::getRuntimeErrorReport()` result | Returns a string |
| `ErrorCode::INVALID_QUOTE`, `INVALID_UNQUOTE`, `INVALID_CHARACTER` | Removed |

Writing one of the first four forms in source is a `PHEL012` error. The compiler still emits them, so macros that expand to them keep working. The rest of `php/*` stays. Runtime errors now carry a code: see the [Error Reference](/documentation/reference/errors/).

## 0.51

| Old | New |
|---|---|
| Bare all-caps class as a value: `(def driver-class PDO)` | Write `\PDO`, `(:use PDO)`, or `PDO/class`. A bare name reads as a global constant |
| Constant holding a class name as a member target | Use `php/NAME`, or bind it with `let` first |

The compiler warns at each all-caps site before it fails. See [ADR 0016](https://github.com/phel-lang/phel-lang/blob/v0.51.0/docs/adr/0016-a-bare-all-caps-host-name-reads-by-position.md).

Deprecated (warns under `--warn-deprecations`):

| Old | New |
|---|---|
| `to-php-array` | `to-array` |
| Key-first map destructuring `{:key local}` | Binding-first `{local :key}` |

## 0.50

Everything that printed a deprecation notice in 0.49 is gone. Run your tests with `--warn-deprecations` on 0.49 first. A clean run means the upgrade is a plain version bump.

| Old | New |
|---|---|
| `push`, `put`, `unset` | `conj`, `assoc`, `dissoc` |
| `put-in`, `unset-in` | `assoc-in`, `dissoc-in` |
| `values` | `vals` |
| `function?`, `hash-map?` | `fn?`, `map?` |
| `id` | `identical?` |
| `str-contains?` | `phel.string/contains?` |
| `set-meta!` | `with-meta` |
| `#\| \|#` and bare `#` comments | `;` or `;;` |
| `\|(...)` short functions | `#(...)` with `%` |
| `,` and `,@` unquote | `~` and `~@` |
| `foo$` auto-gensym | `foo#` |
| Lazy seqs print as `@[1 2 3]` | Print as `(1 2 3)` |
| Wrong arity on a core fn was ignored | Raises an arity error. `arity` reports `0` for multi-arity fns |
| `(max)`, `(min)` threw at runtime | Compile error `PHEL002` |
| Unresolved `(:require ...)` failed on first use | Fails at require time |
| Gacela 1, `symfony/console` 6 | `gacela-project/gacela ^2.0`, `symfony/console ^7.3\|^8.0`. Rename `DependencyProvider` classes to `Provider` |
| `phel index --out` | `--output` (`-o`) |
| `phel config --json` | `--format=json` (`-f json`) |

{% <callout kind="warning"> %}
`,` and `foo$` fail silently. `,` is now whitespace, so `` `(f ,x) `` still parses but quotes `x` instead of unquoting it. `foo$` is now an ordinary symbol, so a macro that binds `tmp$` compiles but loses its unique name. Search everything that generates Phel, not only `.phel` files:

```bash
grep -rnE ",[A-Za-z0-9_(\[{'\`~@:*+-]" --include='*.phel' src/ tests/
```
{% </callout> %}

## 0.49

No breaking changes. [0.49 release notes](/releases/0-49-arity-lane/).

## 0.48

No breaking changes. [0.48 release notes](/releases/0-48-step-into/).

## 0.47

No breaking changes. [0.47 release notes](/releases/0-47-clear-signals/).

## 0.46

| Old | New |
|---|---|
| `PhelConfig` `setX()` setters | `withX()` methods |
| `useLayout()`, `useNestedLayout()`, `useFlatLayout()` | `withLayout(ProjectLayout::...)` |
| `setX()` on `PhelBuildConfig`, `PhelExportConfig` | `withX()` methods |
| `phel build` exited `0` when compilation aborted | Exits non-zero. CI may start failing as intended |
| Broken `phel-config.php` threw a stack trace | Clear error naming the file, exit code 1 |

The incremental build cache now recompiles namespaces that depend on a changed one.
