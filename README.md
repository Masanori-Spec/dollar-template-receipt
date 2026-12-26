# DollarTemplateReceipt

[配布ZIPをダウンロード](./DollarTemplateReceipt-v1.0.zip)。GitHubの「Code → Download ZIP」ではなく、この配布ZIPを使ってください。


A local regression workbench for migrating document/message templates that use **Python string.Template** dollar placeholders. Changing a placeholder's bracing, mapping source, keyword override, or strict/safe policy may silently alter the rendered text or error behavior. Preserve selected rendering, bindings and Unicode-offset observations and obtain a minimum permitted policy-change receipt. This is plain string substitution, not a shell, environment expansion, template execution engine, HTML sanitizer, or security validator. All examples are fabricated non-personal strings.

Example: template `$a ${a} $$` with mapping a=A produces `A A $`; keyword a=K overrides both mapped slots, while an explicit empty keyword removes both. With malformed `${a$z}`, safe substitution retains the invalid dollar opener but can still substitute the inner z. Strict substitution stops at the first invalid or missing occurrence; ordering changes whether KeyError or ValueError is observed. A safe result is not assumed to be free of missing/invalid placeholders.

## Run offline

Requirements: CPython 3.12 and matching semantic probes (verified 3.12.16). Standard library only, no network, file template discovery, environment access, external service, account, shell, arbitrary code or paid dependency. Untrusted template/value text is handled as inert UTF-8 bytes; do not subsequently execute rendered content. Extract ZIP into a fresh directory.

```sh
python3 -B dollar_template.py plan examples/01-mapping-vs-keyword-precedence.json --out receipt.json --export replay
python3 -B dollar_template.py check examples/01-mapping-vs-keyword-precedence.json receipt.json
python3 -B replay/replay.py replay/recipe.json --out-dir rerun
```

Fresh paths only. Success exports standalone replay.py, recipe, trace, observations, exact UTF-8 output (no added newline) and per-fixture token JSON. Output may contain NUL, line breaks and astral characters. Strict failure has zero selected output; the shadow safe output and strict error are still in diagnostic evidence. Safe output is certified only as the declared native safe behavior, never as "fully substituted" or safe to execute. Declare missing_count and invalid_count observations if these matter. HOLD creates no accepted export. Shared exit_code/stderr_hex diagnostic is app status 0/1 and encoded structured JSON, not subprocess status/stderr. Exit plan/replay 0 certified, 3 HOLD, 2 input/I/O error; check verifies the whole recomputed receipt (including correct HOLD) returning 0.

## Contract v1

- 1–48 independent sites each has old and 1–5 distinct choices, first candidate. Stage 0 empty; other stages evaluate each selected template/binding set independently, no implicit pipeline or recursive substitution.
- Policy: template/mapping/keywords each select slot A/B/C/S/O, mode strict/safe. Map and keyword values are literal Unicode scalar strings supplied in fixture, not process environment or executable objects. Strict invokes Template.substitute(mapping, **keywords); safe invokes safe_substitute with same inputs. Keyword entries override mapping entries, including empty string values. No customized delimiter, subclass, arbitrary regular expression or code execution.
- Fixture: 1–6 named fixtures, exact five keys in templates, mappings and keywords; template <=256 Unicode codepoints; each mapping/keyword dict <=16 entries, ASCII identifier keys of length <=32, Unicode scalar values <=128 codepoints; total raw UTF-8 bytes of templates and keys/values across all slots <=8192. Surrogate codepoints rejected; valid Unicode scalar string including NUL and newline allowed. Probes <=16 distinct nonempty lowercase hex byte strings (1–8 bytes). No actual personal or confidential values required.
- Literal template grammar is actual default string.Template: `$$` escapes, `$identifier` uses the longest ASCII identifier (letter or underscore first, then ASCII letters/digits/underscore), `${identifier}` disambiguates adjacent characters. Matching names retain original case (mapping lookup case-sensitive). Non-ASCII letters, unmatched braces and other invalid sigils do not form identifiers. Invalid dollar matches only its dollar, so remaining text may contain further valid placeholders. Literal replacements are not recursively scanned. Template identifiers themselves may be longer than 32 but bounded by template size; mapping keys are bounded 32, so such names are missing.
- Model records every literal run plus escaped, named, braced and invalid token. For each: source span in codepoints and UTF-8 bytes (half-open), exact raw string, binding source (literal/escape/mapping/keyword/missing/invalid), emitted safe text and half-open safe-output spans in both coordinate systems. Empty value produces zero-width emitted span. Tokens after strict error are **safe-shadow provenance only**; not partial strict output. Identifiers are valid first-occurrence order, deduplicated; tokens and matches count repeated occurrences separately.
- strict_error is {type, detail}, with missing KeyError detail the key without repr quoting or ValueError's observed line/column string. CPython's reported positions use one-based Unicode codepoint line/column following splitlines behavior, including CRLF and recognized Unicode separators. The first bad match in template order decides strict failure. Valid syntax with missing key is is_valid true but strict KeyError; is_valid is not a complete-binding check.
- Views: 1–60 named observations id/fixture/stage/metric/target old/candidate/soft; at least one hard target. count additionally requires declared byte probe (non-overlapping occurrences). Metrics: state/status/output_hex/size/valid_utf8/lf_count/nul_count/counts/count, parts, template_valid, identifiers, tokens, matches, strict_error, safe_output_hex, strict_output_hex, slot_count, missing_count, invalid_count, keyword_count, mapping_count, escaped_count, shadowed_keys (all keys present in both dicts, even unused), value_evidence, diagnostic, unsafe_hex. The complete binding and template literals are in parts.
- Actual CPython both strict and safe, is_valid, get_identifiers and Template.pattern match sequence are independently checked against the manual scanner. Actual/model mismatch or unsupported runtime HOLD. Selected strict errors are invalid stages; safe may legitimately preserve unresolved/malformed text only if allowed. Old invalid stage HOLD; selected candidate may repair via allowed valid choices. Identical successful policies cached within one fixture trace; separate traces re-evaluated.
- Lexicographic optimization: number of candidate-changed sites, all-view differences from candidate, then choice-index vector; hard target observations equal declared references. Exhaust first successful depth before proof, cap <=10,000 vectors(default 10,000), HOLD if cap stops proof. JSON input/receipt cap 6 MB. Limited to declared fixtures/choices, never automatically repairs arbitrary text.

## Tests and sources

```sh
python3 -B tests/oracle.py
python3 -B tests/matrix.py
python3 -B tests/release.py
sha256sum -c SHA256SUMS
```

Primary references: [Python 3.12 string.Template documentation](https://docs.python.org/3.12/library/string.html#template-strings), [CPython v3.12.16 Lib/string.py](https://github.com/python/cpython/blob/v3.12.16/Lib/string.py). Built-in Template already renders individual inputs. This workbench adds fixture-based observation preservation, explicit shadowing and span witness, exact byte comparisons and bounded minimum allowed policy changes. It does not reproduce or run template expressions.

Independent oracle uses a separate ASCII regex/token scanner and Unicode line-break/codepoint-to-byte accounting, exact rendering, first error selection, full Cartesian policy optimizer; production scanner walks characters manually. Native Template strict/safe/validity/identifiers/pattern are compared. All tests synthetic. Results in VALIDATION.md and verification JSON. MIT, reused MIT Receipt scaffold contributor notices retained. CPython is external runtime, not bundled.
