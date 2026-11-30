---
layout: page
title: Known Bugs
parent: Engine Limitations
parent_url: /engine-limitations/
verification: verified
test_scripts: complete
description: Platform-specific SFMC SSJS behaviors that differ from documented or expected behavior — the switch default bug, Rows.Retrieve, GetPostData, and more.
---

These are behaviors in SFMC SSJS that are inconsistent with the official documentation or with standard JavaScript expectations. They are not theoretical — they have been observed by practitioners and documented in community resources.

{% include callout.html type="info" content="This page covers features that are **broken** or that **do not exist at runtime** despite being officially documented. For working features whose behavior merely differs from the docs (wrong return types, undocumented properties, etc.), see [Differs from Official Docs](/engine-limitations/differs-from-docs/)." %}

## Additional native method absences {#additional-native-absences}

[`Object.fromEntries`](/ecmascript-builtins/object-methods/#fromentries), [`Array.prototype.toReversed`](/ecmascript-builtins/array-methods/#toreversed), [`toSorted`](/ecmascript-builtins/array-methods/#tosorted), [`toSpliced`](/ecmascript-builtins/array-methods/#tospliced), and [`String.prototype.replaceAll`](/ecmascript-builtins/string-methods/#replaceall) were absent without polyfills in separate Marketing Cloud Engagement CloudPage requests before Core loading, with Core 1.1.1, and with Core 1.1.5: each member was `undefined` and a direct call threw. The linked reference sections contain the corresponding tests. This evidence does not establish email execution behavior or a replacement implementation.

## switch break Can Escape a Function (the "default May Not Execute" bug) {#switch-break-escape}

**Severity: High** — silently returns `undefined` and skips code after the `switch`

Community lore says the `default` case of a `switch` "may not execute" in SFMC SSJS. Live CloudPage probing (Core 1.1.5, `MCDEV_Training_QA`) shows that framing is a **symptom, not the root cause** — and it is misleading. A last-clause `default` on a no-match path executes **reliably**:

```javascript
// ✅ default runs normally on a no-match path — no break executes here
var out = "PRE";
switch ("unknown") {
    case "active":   out = "A"; break;
    case "inactive": out = "I"; break;
    default:         out = "DEF";   // runs -> out === "DEF"
}
```

The real defect is in the underlying [Jint](https://github.com/sebastienros/jint) engine's `break` handling: **an executed `break` inside a `switch` that sits inside a function can abnormally complete the function** — the function returns `undefined` and any statements after the `switch` are skipped. When that swallowed code was the caller's fallback (often reached via `default`), it looks like "`default` didn't run", but the trigger is the **executed `break`**, not the `default` keyword.

```javascript
// ⚠️ break inside a switch inside a function can make the function return undefined
function classify(status) {
    var out = "PRE";
    switch (status) {
        case "active":   out = "A"; break;   // a matched break can escape the function
        case "inactive": out = "I"; break;
        default:         out = "DEF";
    }
    return out;                              // ⚠️ may be skipped -> caller sees undefined
}
```

Probing shows the fault is **intermittent across compilations** — the same source flipped between the correct value and `undefined` on different deploys, while staying perfectly stable within a single request. That flakiness is why the community reports it as "*may* not execute". A top-level `switch` (not wrapped in a function) executed normally in every probe.

This matches a documented Jint bug: an unlabeled `break` inside a `switch` was not always absorbed, so it "propagated out as a Break completion — skipping statements after the switch and, at function scope, making the body complete abnormally so the function returned undefined" ([jint#2607](https://github.com/sebastienros/jint/pull/2607)). SFMC runs an engine build old enough to still hit this.

**Safe workaround:** avoid relying on a value that has to survive a `break` inside a function-scoped `switch`. Prefer a lookup map or `if`/`else if`, or assign a result variable and `return` it via a path that does not depend on post-`switch` code:

```javascript
// Option 1: lookup map — no switch, no break, no escape
function classify(status) {
    var map = { active: "A", inactive: "I" };
    return map[status] || "DEF";
}

// Option 2: if / else if for the fallback
function classify(status) {
    if (status === "active")   return "A";
    if (status === "inactive") return "I";
    return "DEF";
}
```

**ESLint rule:** `sfmc/ssjs-no-switch-default` warns about relying on `default`; treat it as a broader hint to avoid function-scoped `switch`/`break` for critical control flow.

Related: SSJS `switch` also has [no fall-through of any kind](#switch-no-fallthrough) — a separate, consistently reproducible limitation.

{% include test-script.html bundle="engine-limitations--known-bugs" chapter="switch-break-escape" %}

---

## switch Has No Fall-Through (Empty Labels and Break-less Cases) {#switch-no-fallthrough}

**Severity: High** — silently skips shared and cascading case bodies

The SFMC SSJS engine performs **no `switch` fall-through of any kind** — runtime-verified on a live CloudPage. A matched `case` executes only its own statements up to the next `case`/`default`; nothing cascades. Three consequences all fail where browser JavaScript would fall through:

- An **empty leading label** does not share the next label's body — `case "admin": case "superuser": …` runs nothing for `"admin"`.
- A **break-less body** does not cascade into the following case.
- A matched case never cascades into a following **`default`** clause.

Numeric switches behave the same way. Only direct, self-contained matched cases work. This is a distinct issue from the intermittent [`break` escaping a function](#switch-break-escape) above: no-fall-through is consistent and reproducible on every run, whereas the `break`-escape fault is flaky across compilations. What they share is the practical advice — do not depend on `switch` for control flow that must run; use `if` / a lookup map instead.

```javascript
var level = "admin";
var access = "";

// ❌ empty leading label — the shared body never runs for "admin"
switch (level) {
    case "admin":
    case "superuser":
        access = "Full access";
        break;
}
// access stays "" for "admin"; it is "Full access" only for "superuser"

// ❌ break-less body — does NOT cascade into the next case
switch (level) {
    case "admin":
        access = "Admin";      // runs, but execution stops here
    case "superuser":
        access = "Super";      // never reached for "admin"
        break;
}
```

**Safe workaround:** Give every case its own break-terminated body (duplicate the shared statements under each label), or replace the switch with `if` / a lookup map.

**ESLint rule:** `sfmc/ssjs-no-switch-fallthrough` flags empty stacked labels and break-less case bodies.

{% include test-script.html bundle="engine-limitations--known-bugs" chapter="switch-no-fallthrough" %}

---

## A String Literal Ending in an Escaped Backslash Aborts the Page {#string-literal-trailing-backslash}

**Severity: High** — the whole CloudPage fails with HTTP 422 before a single line runs, with no error message

A string literal whose **last character is an escaped backslash** is valid JavaScript but can kill the page. Each of these, alone in an otherwise working CloudPage, returned HTTP 422 and no output at all:

```javascript
var a = "\\";       // ❌ HTTP 422
var b = '\\';       // ❌ single quotes too
var c = "a\\";      // ❌ any text before the backslash
var d = "\\\\";     // ❌ two backslashes at the end
```

The same backslash anywhere **except** right before the closing quote is fine:

```javascript
var e = "\\a";      // ✅ backslash first, text after it
var f = "a\\b";     // ✅ backslash in the middle
var g = "\\ ";      // ✅ a character after it — even a space
var h = /\\/;       // ✅ regex literal
// var i = "\\";    ✅ inside a // comment
```

The value is not the problem — when the page does run, `"\\"` is correctly one backslash. The failure happens while the script is read: some step before the JavaScript parser seems to take the closing `\"` for an escaped quote, so the string looks unterminated. Whether the page then fails depends on the quotes that follow: in testing, adding any later `"` — even inside a comment — let the same line run. Do not rely on that; treat every string that ends in an escaped backslash as fatal.

**Safe workaround:** build the backslash with `String.fromCharCode(92)`:

```javascript
var BS = String.fromCharCode(92);   // one backslash
var path = "Content Builder" + BS + folderName;
var escaped = "a" + BS;             // ends in a backslash, no literal needed
```

This hits code that escapes characters for a regex or a JSON string — `source += "\\" + c;` inside a helper function failed the same way. Keep a `BS` variable instead.

{% include test-script.html bundle="engine-limitations--known-bugs" chapter="string-literal-trailing-backslash" %}

---

## The RegExp Constructor Ignores Its Flags {#regexp-constructor-flags-ignored}

**Severity: High** — silent wrong results: case-insensitive checks reject valid input, global replaces stop after the first match

`new RegExp(pattern, flags)` and `RegExp(pattern, flags)` build a working pattern but **drop the `flags` argument** without an error. The `g`, `i` and `m` flags only work in literal syntax.

```javascript
new RegExp("^gold$", "i").test("Gold");      // false — expected true
"a1a2".replace(new RegExp("a", "g"), "x");   // "x1a2" — expected "x1x2"
new RegExp("a", "g").global;                 // false — expected true
/^gold$/i.test("Gold");                      // true — the literal works
```

**Safe workaround:** use a literal when the pattern is static. For a dynamic case-insensitive match, lower-case both the pattern text and the subject (`new RegExp("^" + term.toLowerCase() + "$").test(input.toLowerCase())`); for a dynamic global replace of plain text, use `str.split(text).join(replacement)`. Details, and the SFMC-only inline `(?i)` / `(?m)` options, are on [Regular Expressions](/ecmascript-builtins/regular-expressions/#constructor-flags) and in [Differs from Official Docs](/engine-limitations/differs-from-docs/#regexp-constructor-flags-ignored).

{% include test-script.html bundle="ecmascript-builtins--regular-expressions" chapter="constructor-flags" %}

---

## Bare-name Recipient Does Not Exist

**Severity: High** — the alias is `undefined`

The bare-name global `Recipient` is documented as an alias for [`Platform.Recipient`](/platform-objects/platform-recipient/), but runtime testing on CloudPages shows it is **undefined both before and after** `Platform.Load("core", ...)` — it does not exist as a usable alias.

```javascript
// ❌ undefined regardless of Platform.Load — throws when you call a member
var v = Recipient.GetAttributeValue("FirstName");

// ✅ Use the fully-qualified Platform.Recipient
var v = Platform.Recipient.GetAttributeValue("FirstName");

// ✅ Or Attribute.GetValue after Platform.Load("core", ...)
Platform.Load("core", "1.1.5");
var v2 = Attribute.GetValue("FirstName");
```

**Works correctly:** [`Platform.Recipient.GetAttributeValue(...)`](/platform-objects/platform-recipient/), or [`Attribute.GetValue(...)`](/core-library/attribute/) after `Platform.Load`.

{% include test-script.html bundle="engine-limitations--known-bugs" chapter="bare-name-recipient-does-not-exist" %}

---

## Repeating a Lookup in One Request Returns the Stale Result {#lookup-request-scoped-query-cache}

**Severity: High** — a read after a write silently returns the pre-write value

Within a single request the engine caches the result of a data-extension query. Issuing the **same** `Platform.Function.Lookup(deName, returnField, field, value)` a second time returns the **first** result, even if rows were written in between. The call does not throw and there is no indication that the value is stale.

```javascript
Platform.Load("core", "1.1.5");

Platform.Function.Lookup("MyDE", "Val", "Email", "a@example.com");  // null — no row yet
Platform.Function.InsertData("MyDE", ["Email", "Val"], ["a@example.com", "v1"]);

// ❌ still null — the identical query is served from the request cache
Platform.Function.Lookup("MyDE", "Val", "Email", "a@example.com");

// ✅ a different FILTER COLUMN reads the new row
Platform.Function.Lookup("MyDE", "Val", "Grp", "grp1");            // "v1"
```

This is not write lag: in the runtime probe a differently-shaped query issued **between** the two identical calls returned the post-write value, so the data was demonstrably current while the repeated query was not.

The cache key is the **(data extension, filter)** pair, not the literal argument list:

| Second call | Fresh? |
|---|---|
| Identical call | ❌ stale |
| Same filter written with the **array** form of `whereFieldNames` / `whereFieldValues` | ❌ stale |
| Same filter, **different `returnField`** | ❌ stale |
| **Different filter column** | ✅ fresh |
| [`LookupRows`](/platform-functions/lookuprows/) with the same filter | ✅ fresh |

Switching to the array form or changing the returned field is therefore **not** a workaround. Structure scripts so each distinct query is issued at most once, and never re-read a row whose absence you queried earlier in the same request. See [Lookup](/platform-functions/lookup/).

{% include test-script.html bundle="engine-limitations--known-bugs" chapter="lookup-request-scoped-query-cache" %}

---

## GetPostData() Can Only Be Called Once

**Severity: Medium** — second call returns empty string

`Platform.Request.GetPostData()` reads the raw POST body. However, the body can only be read **once per request**. Subsequent calls return an empty string.

```javascript
// ❌ Second call returns ""
var body1 = Platform.Request.GetPostData(); // correct
var body2 = Platform.Request.GetPostData(); // returns ""

// ✅ Store in a variable and reuse
var postBody = Platform.Request.GetPostData();
var asJson = Platform.Function.ParseJSON(postBody + "");
var asText = postBody; // reuse the cached value
```

{% include test-script.html bundle="engine-limitations--known-bugs" chapter="getpostdata-can-only-be-called-once" %}

---

## Array.prototype.slice Throws on the No-Argument Form {#array-slice-no-arg-throws}

**Severity: Low** — throws instead of copying

`Array.prototype.slice` handles positive **and** negative indices correctly in SFMC SSJS (`slice(1, 3)`, `slice(-2)`, `slice(1, -1)` all return the expected ranges — runtime-verified). The one bug is the **no-argument** form `slice()`, which throws instead of returning a shallow copy.

```javascript
[0, 1, 2, 3, 4].slice();
// Expected: [0, 1, 2, 3, 4]  (shallow copy)
// Actual:   THROWS "Index was outside the bounds of the array."
```

Pass an explicit start index — `arr.slice(0)` — to copy the whole array, or use the [slice polyfill](/engine-limitations/polyfills/#array-prototype-slice).

{% include test-script.html bundle="engine-limitations--known-bugs" chapter="array-slice-no-arg-throws" %}

---

## Array.prototype.sort Throws Without a Compare Function {#array-sort-no-compare-throws}

**Severity: Low** — throws instead of default sort

`Array.prototype.sort(compareFn)` works correctly in SFMC SSJS when you pass a compare function (numeric and string comparators both sort as expected — runtime-verified). The **no-argument** form `sort()` (default lexicographic order) throws.

```javascript
[3, 1, 4, 1, 5].sort();
// Expected: [1, 1, 3, 4, 5]  (default string compare)
// Actual:   THROWS "Failed to compare two elements in the array."
```

Always pass an explicit compare function, or use the [sort polyfill](/engine-limitations/polyfills/#array-prototype-sort) if you need the default order.

{% include test-script.html bundle="engine-limitations--known-bugs" chapter="array-sort-no-compare-throws" %}

---

## Array.prototype.splice — splice(start) Throws and the Insert Form Ignores Parameters {#array-splice-bugs}

**Severity: Medium** — throws or silent incorrect behavior

`Array.prototype.splice(start[, deleteCount[, item1 … itemN]])` works correctly in SFMC SSJS **only** for the two-argument delete form `splice(start, deleteCount)` (an over-large `deleteCount` is clamped to the remaining length — runtime-verified). Two forms are broken:

- The **one-argument** form `splice(start)` throws `Index was outside the bounds of the array.`
- The **insert** form: as soon as a third argument (`item1`) is passed, the engine ignores `start` and `deleteCount` and just overwrites from the left with the items to insert.

```javascript
var arr = [1, 2, 3, 4, 5];
arr.splice(2);
// Expected: removes from index 2 on, arr becomes [1, 2]
// Actual:   THROWS "Index was outside the bounds of the array."

arr.splice(2, 1, 'a');
// Expected: removes element at index 2, arr becomes [1, 2, 'a', 4, 5]
// Actual:   first element is replaced = ['a', 2, 3, 4, 5] as if you ran arr.splice(null, null, "a");
```

Use the two-argument delete form `splice(start, arr.length)` in place of `splice(start)`, or the [splice polyfill](/engine-limitations/polyfills/#array-prototype-splice) for the one-argument delete form and any insert.

{% include test-script.html bundle="engine-limitations--known-bugs" chapter="array-splice-bugs" %}

---

## Array.prototype.lastIndexOf Always Returns -1 {#array-lastindexof-always-minus-one}

**Severity: Low** — incorrect result

`Array.prototype.lastIndexOf` is present but always returns `-1`.

```javascript
[1, 2, 3, 2].lastIndexOf(2);
// Expected: 3
// Actual:   -1
```

Use the [lastIndexOf polyfill](/engine-limitations/polyfills/#array-prototype-lastindexof).

{% include test-script.html bundle="engine-limitations--known-bugs" chapter="array-lastindexof-always-minus-one" %}

---

## ParseJSON Throws on a Non-String Object/Array (not on null/undefined) {#parsejson-throws-non-string-object}

**Severity: Medium** — causes page to error

A common belief is that `Platform.Function.ParseJSON()` throws a 500 on `null`/`undefined` — **runtime verification disproves this**. Passing `null`, `undefined`, an empty string, or invalid JSON returns **`null`** (it does **not** throw). The genuine error cases are a **wrong argument count** (zero args, or a second argument) and a **non-string object/array** argument, which throw an engine `InvalidOperationException`.

```javascript
// ✅ null / undefined / invalid / empty input returns null — no error
var data = Platform.Function.ParseJSON(responseBody);
if (data) {
    // safe to use
}

// ❌ Passing an array or any non-string object THROWS
var bad = Platform.Function.ParseJSON(["a", "b"]);

// ✅ Coerce to a string first with + "" so non-string scalars stay valid input
var safe = Platform.Function.ParseJSON(responseBody + "");
```

Always check the return value for `null` rather than relying on a thrown error. See the [ParseJSON reference](/platform-functions/parsejson/) for the full runtime-verified behavior.

**ESLint rule:** `sfmc/ssjs-prefer-parsejson-safe-arg` auto-fixes the string-coercion pattern.

{% include test-script.html bundle="engine-limitations--known-bugs" chapter="parsejson-throws-non-string-object" %}

---

## ParseJSON Boolean Arguments Return CLR `"True"` / `"False"` {#parsejson-boolean-arguments-return-clr-true--false}

**Severity: Low** — accepted, but conversion is unexpected

[`Platform.Function.ParseJSON`](/platform-functions/parsejson/) accepts a boolean argument without throwing, but the host stringifies it with CLR capitalization. The result is the string `"True"` or `"False"` — not a boolean primitive, and not the same as parsing the JSON text `"true"` / `"false"` (those return the lowercase strings `"true"` / `"false"`, because top-level JSON scalars stay strings in this engine).

```javascript
// ❌ Looks like a JSON boolean, but returns CLR text
var a = Platform.Function.ParseJSON(true);   // "True"  (string)
var b = Platform.Function.ParseJSON(false);  // "False" (string)

// ✅ JSON-text form (still a string scalar — not a boolean primitive)
var c = Platform.Function.ParseJSON("true");   // "true"
var d = Platform.Function.ParseJSON("false");  // "false"

// ✅ Prefer an explicit object/array JSON string when you need real booleans inside
var e = Platform.Function.ParseJSON('{"ok":true}');
Write(e.ok); // true (boolean property)
```

Pass a JSON string (or a number when that is intentional). Do not rely on boolean arguments for JSON-boolean semantics.

{% include test-script.html bundle="engine-limitations--known-bugs" chapter="parsejson-boolean-arguments-return-clr-true--false" %}

---

## HTTPHeader.SetValue Boolean Values Emit CLR `"True"` / `"False"` {#httpheader-setvalue-boolean-clr-true--false}

**Severity: Low** — accepted, but conversion is unexpected

[`HTTPHeader.SetValue`](/core-library/httpheader/#setvalue) accepts a boolean `value` without throwing, but the outbound response header uses CLR capitalization (`True` / `False`) rather than lowercase `true` / `false`.

```javascript
Platform.Load("core", "1.1.5");

// ❌ Accepted, but the response header is "True" / "False"
HTTPHeader.SetValue("X-Flag", true);   // outbound: X-Flag: True
HTTPHeader.SetValue("X-Flag", false);  // outbound: X-Flag: False

// ✅ Prefer an explicit string when the exact token matters
HTTPHeader.SetValue("X-Flag", "true");
```

Prefer a string (or a number when that is intentional). Do not rely on boolean arguments when clients expect lowercase tokens.

{% include test-script.html bundle="engine-limitations--known-bugs" chapter="httpheader-setvalue-boolean-clr-true--false" %}

---

## Write Uses CLR Stringification, Not JavaScript `toString()` {#write-clr-tostring}

**Severity: Medium** — easy to mistake for `[object Object]` / lowercase booleans

[`Write`](/core-library/write/) and [`Platform.Response.Write`](/platform-objects/platform-response/#write) accept non-string values without throwing, but the host stringifies them with .NET conversion — not JavaScript `toString()`. Plain objects become a CLR Dictionary type name, arrays become `System.Collections.ArrayList`, and booleans become capitalized `True` / `False`. Numbers still look like JS (`42`). The same object's own `.toString()` remains `[object Object]`.

```javascript
Platform.Load("core", "1.1.5");

// ❌ Not "[object Object]" — CLR Dictionary type name
Write({});

// ❌ Emits "True" / "False", not "true" / "false"
Write(true);

// ✅ Serialize objects; pass strings when the exact token matters
Write(Stringify({ a: 1 }));
Write("true");
```

Use [`Stringify`](/core-library/stringify/) for objects and arrays. Prefer an explicit string when clients or parsers expect lowercase boolean tokens.

{% include test-script.html bundle="engine-limitations--known-bugs" chapter="write-clr-tostring" %}

---

## new on User-Defined Constructors {#new-on-user-defined-constructors}

**Severity: Low** — behavior depends on pattern

Using `new` with a user-defined constructor that uses the **revealing module pattern** (explicitly `return`s a service object) may fail:

```javascript
// ❌ May fail if MyService() returns an object via 'return service'
var svc = new MyService(config);

// ✅ Call without new (factory pattern)
var svc = MyService(config);
```

`new` works reliably with: `Date`, `RegExp`, `Error`, `Object`, `Array`, `WSProxy`, `Script.Util.HttpRequest`.

{% include test-script.html bundle="engine-limitations--known-bugs" chapter="new-on-user-defined-constructors" %}

---

## DataExtension.Init Requires the External Key {#dataextension-init-requires-external-key}

**Severity: Medium** — Name binding looks like a success but Fields/Rows reads fail

[`DataExtension.Init(key)`](/core-library/dataextension/#init) resolves by **External Key** (`CustomerKey`), matching the official docs. Passing the **display Name** when it differs from `CustomerKey` still returns an instance stub (Init never throws), but **`Fields.Retrieve` returns an empty array**, **`Fields.Add` returns `"Error"`**, and **`Rows.Retrieve` does not see rows** — even though a `Rows.Add` on that stub can still write into the real DE. Prefer the External Key for every Core `DataExtension` call.

```javascript
Platform.Load("core", "1.1.5");

// ❌ display Name when it differs from CustomerKey — Fields/Rows reads fail
var broken = DataExtension.Init("My Display Name");
broken.Fields.Retrieve(); // length 0

// ✅ External Key
var de = DataExtension.Init("MyDE_ExternalKey");
de.Fields.Retrieve(); // real columns
```

Note: `Platform.Function.LookupRows` looks up by **Data Extension name**, not External Key — the opposite of Core `DataExtension.Init`.

{% include test-script.html bundle="engine-limitations--known-bugs" chapter="dataextension-init-requires-external-key" %}

---

## An ENT.-Prefixed Key Silences Fields.Retrieve and Rows.Retrieve {#ent-prefix-retrieve-empty}

**Severity: High** — reads silently return nothing while writes on the very same instance succeed

The `ENT.` prefix is what makes a parent-owned, shared Data Extension addressable from a child Business Unit: with it, [`DataExtension.Init`](/core-library/dataextension/#init) `Rows.Add` writes land in the real DE and `Platform.Function.InsertDE` / `LookupRows` / `Lookup` / `DeleteDE` all resolve. Without it, a child BU cannot reach the DE at all — `LookupRows` reports *A Data Extension of this name does not exist*.

The bug is that Core's two read methods do not understand that prefix. On an instance built from an `ENT.`-prefixed key, `Fields.Retrieve()` and `Rows.Retrieve()` both return an **empty array** — not an error, not `null` — even while `Rows.Add` on that same instance is writing successfully and `LookupRows` reads the written row straight back.

This is **not** a cross-BU restriction and **not** an artefact of the DE being empty. Run on the DE's own **owning** Business Unit, the unprefixed key returns the real 3 fields and 2 rows while the `ENT.`-prefixed key — same DE, same request — still returns `[]` for both. And a DE with **zero** rows returns its field definitions correctly, so `Fields.Retrieve()` never depended on row count. The prefix alone is the trigger. From a child BU the consequence is total: the prefixed spelling reads empty and the unprefixed one does not resolve, so there is no spelling of the key that makes Core `Retrieve` work there.

```javascript
Platform.Load("core", "1.1.5");

// On the OWNING Business Unit — the same DE, two spellings, one request
DataExtension.Init("MyDE_ExternalKey").Fields.Retrieve();     // ✅ 3 fields
DataExtension.Init("MyDE_ExternalKey").Rows.Retrieve();       // ✅ 2 rows
DataExtension.Init("ENT.MyDE_ExternalKey").Fields.Retrieve(); // ❌ length 0
DataExtension.Init("ENT.MyDE_ExternalKey").Rows.Retrieve();   // ❌ length 0

// From a CHILD Business Unit the prefix is mandatory — and reads are still empty
var de = DataExtension.Init("ENT.MyDE_ExternalKey");
de.Rows.Add({ FieldName1: "abc", FieldName2: "d", FieldName3: "s" }); // 1 — the write really lands
de.Rows.Retrieve();                                  // ❌ length 0

// ✅ read it back through Platform.Function instead
Platform.Function.LookupRows("ENT.MyDE_ExternalKey", "FieldName1", "abc"); // the row
```

Use `Platform.Function.LookupRows` / `Lookup` for every read against an `ENT.`-prefixed key, and never treat an empty `Rows.Retrieve()` or `Fields.Retrieve()` there as proof that the DE is empty or column-less.

Two further quirks on the `ENT.` path, both observed with a same-schema local Data Extension as the control:

- A write that omits a column is rejected. `Rows.Add` and `InsertDE` succeeded when every field of the shared DE was supplied and failed when one was left out, while the local control accepted the same partial shapes. Whether the shared DE's columns are flagged required was not established, so treat "always supply every column" as the safe rule rather than a proven engine difference.
- `Platform.Function.DeleteDE` returns `null` whether or not it deleted anything. Naming only the primary key left the row in place; naming every column with its value removed it. Always verify a delete with a follow-up `LookupRows`.

{% include test-script.html bundle="engine-limitations--known-bugs" chapter="ent-prefix-retrieve-empty" %}

---

## Platform.Load Must Come Before Any Core Usage {#platform-load-before-core}

**Severity: High** — runtime error

`Platform.Load("core", "1.1.5")` must be called before **any** Core library object (`DataExtension`, `Subscriber`, `Email`, etc.) is referenced — not just before it's used.

```javascript
// ❌ Error — DataExtension referenced before Platform.Load
var de = DataExtension.Init("MyDE");
Platform.Load("core", "1.1.5");

// ✅ Load first, always
Platform.Load("core", "1.1.5");
var de = DataExtension.Init("MyDE");
```

Even declaring a variable that holds a Core object before `Platform.Load` can fail.

**ESLint rules:** `sfmc/ssjs-require-platform-load`, `sfmc/ssjs-require-platform-load-order`, `sfmc/ssjs-prefer-platform-load-version`

{% include test-script.html bundle="engine-limitations--known-bugs" chapter="platform-load-before-core" %}

---

## Date.prototype.getMilliseconds Is Off by One {#date-getmilliseconds-off-by-one}

**Severity: Low** — incorrect sub-second value

`Date.prototype.getMilliseconds()` frequently reads back one less than the value the date was constructed with.

```javascript
new Date(2020, 0, 1, 0, 0, 0, 123).getMilliseconds();
// Expected: 123
// Actual:   122

new Date(2020, 0, 1, 0, 0, 0, 555).getMilliseconds(); // 554
new Date(2020, 0, 1, 0, 0, 0, 666).getMilliseconds(); // 665
new Date(2020, 0, 1, 0, 0, 0, 777).getMilliseconds(); // 776
// Some values are exact: 0, 111, 222, 333, 444, 888, 999
```

Never compare or store sub-second precision from a `Date`. Round to whole seconds, or read milliseconds from `getTime()` arithmetic if you must. The UTC variant `getUTCMilliseconds()` was accurate at the epoch in testing, but treat local millisecond precision as unreliable.

{% include test-script.html bundle="engine-limitations--known-bugs" chapter="date-getmilliseconds-off-by-one" %}

---

## new Date(otherDate) Drops the Milliseconds {#date-copy-drops-milliseconds}

**Severity: Medium** — a copied date silently differs from the original

Copying a `Date` object with `new Date(otherDate)` loses its milliseconds. Standard JavaScript copies the full timestamp.

```javascript
var d = new Date(1234567890123);

new Date(d).getTime();             // ❌ 1234567890000
new Date(d.getTime()).getTime();   // ✅ 1234567890123
```

Copy dates with `new Date(d.getTime())`. See the [Date constructor](/ecmascript-builtins/date-methods/#date-constructor) and [Differs from Official Docs](/engine-limitations/differs-from-docs/#new-dateotherdate-drops-the-milliseconds).

{% include test-script.html bundle="ecmascript-builtins--date-methods" chapter="date-constructor" %}

---

## Date.now() Returns a Date Object, Not a Number {#date-now-returns-date-object}

**Severity: Medium** — type mismatch breaks numeric code

`Date.now()` returns a **`Date` object** in the SFMC engine, not the numeric timestamp the spec requires.

```javascript
typeof Date.now();   // "object"  (spec: "number")

// ❌ math on the result is wrong unless you coerce
// ✅ use getTime() for a clean number
var ms = new Date().getTime();   // number of ms since epoch
```

Numeric coercion (`Date.now() + 0`) does recover the epoch milliseconds, but prefer `new Date().getTime()`. See [Differs from Official Docs](/engine-limitations/differs-from-docs/#datenow-returns-a-date-object-not-a-number).

{% include test-script.html bundle="engine-limitations--known-bugs" chapter="date-now-returns-date-object" %}

---

## Date.parse() Returns 0 (Never NaN) for Invalid Strings {#date-parse-returns-zero}

**Severity: Medium** — invalid dates silently become 1970-01-01

`Date.parse()` returns **`0`** (the Unix epoch) for any unparseable string instead of `NaN`, so `isNaN()` cannot detect a bad date.

```javascript
Date.parse("garbage");     // 0   (spec: NaN)
Date.parse("");            // 0   (spec: NaN)
Date.parse("2021-13-45");  // 0   (spec: NaN)
isNaN(Date.parse("garbage")); // false — bad input looks like 1970-01-01
```

Validate date strings yourself before calling `Date.parse()`; do not rely on `NaN` for error detection. Note also that date-only strings parse as **local** midnight, not UTC. See [Differs from Official Docs](/engine-limitations/differs-from-docs/#dateparse-returns-0-never-nan-for-invalid-strings-and-parses-date-only-strings-as-local).

{% include test-script.html bundle="engine-limitations--known-bugs" chapter="date-parse-returns-zero" %}

---

## Function.prototype.length Throws {#functionprototypelength-throws}

**Severity: Medium** — reading a function's arity crashes the page

Reading `fn.length` (the declared argument count) **throws** `Object reference not set to an instance of an object.` in the SFMC engine instead of returning a number. `fn.hasOwnProperty("length")` is `false`.

```javascript
function sum(a, b) { return a + b; }
sum.length;
// Expected: 2
// Actual:   THROWS "Object reference not set to an instance of an object."
```

Track expected arity yourself (a plain variable or constant) rather than reading `fn.length`. Related missing/altered `Function.prototype` members: `fn.name` and `fn.caller` are `undefined`, `fn.toString()` returns `[object Function]` not the source, and `fn.constructor === Function` is `false` — see [Function Methods](/ecmascript-builtins/function-methods/) and [Differs from Official Docs](/engine-limitations/differs-from-docs/#functionprototypetostring-returns-object-function-not-source).

{% include test-script.html bundle="engine-limitations--known-bugs" chapter="functionprototypelength-throws" %}

---

## Math.max / Math.min Throw with 3+ Arguments {#math-max-min-throw}

**Severity: Medium** — the variadic form crashes the page

`Math.max` and `Math.min` are variadic in standard JavaScript, but in the SFMC engine they only accept **exactly two** arguments. Passing **three or more** throws. Passing **fewer** than two does not throw — the engine fills every missing slot with `0`, which silently corrupts the result. The two-argument form is runtime-verified correct.

```javascript
Math.max(1, 5);       // 5   — safe
Math.max(1, 5, 3);    // THROWS "Index was outside the bounds of the array."
Math.max();           // 0   — expected -Infinity

Math.min(1, 5);       // 1   — safe
Math.min(1, 5, 3);    // THROWS "Index was outside the bounds of the array."
Math.min();           // 0   — expected +Infinity
```

### A missing argument becomes `0` {#math-max-min-missing-arg-zero}

The no-argument result is not a special case — it follows from a single rule: **`Math.min(x)` behaves as `Math.min(x, 0)` and `Math.max(x)` as `Math.max(x, 0)`**. The one-argument form therefore returns the wrong value whenever `0` is the more extreme operand, and it does so **without throwing**:

```javascript
Math.min(5);          // 0    — expected 5
Math.max(5);          // 5    — correct only because 5 > 0
Math.min(-7);         // -7   — correct only because -7 < 0
Math.max(-7);         // 0    — expected -7
Math.min(3.5);        // 0    — expected 3.5
Math.max(-3.5);       // 0    — expected -3.5
```

The negative-argument cases are what prove the rule: the argument is not discarded (`Math.min(-7)` is `-7`, not `0`), and a `0` really is taking part (`Math.max(-7)` is `0`, not `-7`). Never call `Math.max` or `Math.min` with a single argument, even when it looks safe — pass both operands explicitly, or use the [polyfill](/engine-limitations/polyfills/#math-max-min).

Compare two values at a time — `Math.max(Math.max(a, b), c)` — fold with a loop, or use the [Math.max / Math.min polyfill](/engine-limitations/polyfills/#math-max-min). See [Math Object](/ecmascript-builtins/math/#max) for the full list of `Math` members and which ES6 methods are missing.

{% include test-script.html bundle="engine-limitations--known-bugs" chapter="math-max-min-throw" %}

---

## Infinity Has an Inverted Sign and Broken Comparisons {#infinity-inverted}

**Severity: Medium** — silent wrong results in numeric edge cases

The global `Infinity` identifier exists (`typeof Infinity` is `"number"`), but the SFMC Jint engine mishandles it. When stringified it shows the **wrong sign**: `String(Infinity)` and `(1/0)` render as `"-infinity"`, while `-Infinity` and `(-1/0)` render as `"infinity"`. Worse, comparisons are also broken — `(Infinity > 0)` and `(1/0 > 0)` both return **`false`** instead of `true` (runtime-verified). `Number.POSITIVE_INFINITY` / `Number.NEGATIVE_INFINITY` do exist (both are numbers), but they carry the same inverted-sign stringification as `Infinity` itself, so they cannot be used to work around the sign bug (see [Number Methods](/ecmascript-builtins/number-methods/#constants-es3)).

```javascript
typeof Infinity;    // "number"
String(Infinity);   // "-infinity"  — inverted sign
(1 / 0);            // "-infinity"  — inverted sign
(Infinity > 0);     // false        — expected true
isFinite(Infinity); // false        — this one is correct
```

Avoid relying on `Infinity` semantics. Use `isFinite(x)` to detect non-finite values — it answers correctly for an actual number, though not for a non-numeric string (see [below](#isfinite-true-for-non-numeric-string)) — and never branch on the sign or ordering of an `Infinity` value. See [Number Methods](/ecmascript-builtins/number-methods/#constants-es3).

{% include test-script.html bundle="engine-limitations--known-bugs" chapter="infinity-inverted" %}

---

## isFinite Returns true for a Non-Numeric String {#isfinite-true-for-non-numeric-string}

**Severity: Medium** — silently accepts unparseable input as a finite number

The global `isFinite(value)` is specified to apply `ToNumber` first and return `false` when the conversion yields `NaN`. In the SFMC Jint engine a **non-numeric string** comes back as `true` instead (runtime-verified) — and so does `Number("abc")`, which is a real `NaN` value. `isFinite(NaN)` written as a literal is correct, so the defect sits in the argument handling, not in the `NaN` comparison itself.

```javascript
isFinite("abc");            // true   — expected false
isFinite(Number("abc"));    // true   — expected false

isFinite(NaN);              // false  — correct
isFinite(undefined);        // false  — correct
isFinite(0 / 0);            // false  — correct
isFinite(Infinity);         // false  — correct
isFinite(42);               // true   — correct
isFinite("42");             // true   — correct
isFinite("");               // true   — but Number("") is NaN here (see workaround caveat below)
isFinite(null);             // true   — correct (ToNumber(null) is 0)
```

Guard untrusted input by coercing explicitly and testing the result:

```javascript
function isFiniteNumber(value) {
    var n = Number(value);
    return !isNaN(n) && isFinite(n);
}
```

This rejects non-numeric strings correctly (`isFiniteNumber("abc")` is `false`). One engine caveat: `Number("")` is `NaN` here (not `0` as the spec requires), so `isFiniteNumber("")` returns `false` even though the empty string coerces to a finite `0` in standard JavaScript. Treat `""` explicitly before coercing if an empty string must count as `0`.

See [Number Methods](/ecmascript-builtins/number-methods/#isfinite).

{% include test-script.html bundle="engine-limitations--known-bugs" chapter="isfinite-true-for-non-numeric-string" %}

---

## Object.prototype.isPrototypeOf Hangs the Engine {#objectprototypeisprototypeof-hangs}

**Severity: High** — the page never renders (request times out)

`Object.prototype.isPrototypeOf` exists in the SFMC Jint engine (`typeof obj.isPrototypeOf` is `"function"`), but **calling it hangs the engine indefinitely** — the CloudPage times out and never returns any output (runtime-verified: a probe that called it produced a request timeout, and removing the call let the same script render). There is no argument form that is safe.

```javascript
typeof ({}).isPrototypeOf;        // "function"  — it appears to exist
// Ctor.prototype.isPrototypeOf(obj);  // HANGS — never call it (request times out)
```

Never call `isPrototypeOf`. To test prototype/instance relationships, compare the constructor directly (`obj.constructor === Ctor`) or walk the prototype chain manually. See [Object Methods](/ecmascript-builtins/object-methods/#isprototypeof).

{% include test-script.html bundle="engine-limitations--known-bugs" chapter="objectprototypeisprototypeof-hangs" %}

---

## Object.prototype.propertyIsEnumerable Always Returns false {#objectprototypepropertyisenumerable-broken}

**Severity: Low** — incorrect result

`Object.prototype.propertyIsEnumerable(prop)` exists in the SFMC Jint engine but is **broken**: it returns `false` even for own enumerable properties (runtime-verified). Use `hasOwnProperty` for own-property checks instead.

```javascript
var o = { a: 1 };
o.propertyIsEnumerable("a"); // false — WRONG, should be true
o.hasOwnProperty("a");       // true  — use this instead
```

See [Object Methods](/ecmascript-builtins/object-methods/#propertyisenumerable) and [Differs from Official Docs](/engine-limitations/differs-from-docs/#objectprototypepropertyisenumerable-broken).

{% include test-script.html bundle="engine-limitations--known-bugs" chapter="objectprototypepropertyisenumerable-broken" %}

---

## Bitwise Operators Throw on a Negative Operand {#bitwise-negative-operand-throws}

**Severity: High** — every bitwise expression aborts the script as soon as a value goes negative

Every bitwise operator in the SFMC Jint engine fails when either operand is negative (runtime-verified). The value's sign, not the operator, is what breaks — a negative value held in a variable behaves exactly like a negative literal. `&`, `|`, `^` and `~` throw `Arithmetic operation resulted in an overflow.`; `<<`, `>>` and `>>>` throw that same message for a negative **left** operand and `Value was either too large or too small for a UInt16.` for a negative **right** operand.

```javascript
5 & 3;        // 1  — non-negative operands are fine
(-1) | 0;     // THROWS "Arithmetic operation resulted in an overflow."
(-1) >>> 0;   // THROWS "Arithmetic operation resulted in an overflow."
5 & (-1);     // THROWS "Arithmetic operation resulted in an overflow."
5 << (-1);    // THROWS "Value was either too large or too small for a UInt16."
```

Test the sign before applying any bitwise operator. This also limits the ES6 `Math` emulations built on bitwise ops: [`clz32`](/ecmascript-builtins/math/#clz32) throws on its first line for a negative argument, and [`imul`](/ecmascript-builtins/math/#imul) accepts non-negative operands only. `<<` additionally does not truncate to 32 bits (`0x80000000 << 1` returns `4294967296`, not `0`), so bitwise code cannot rely on 32-bit wrap-around.

See [Operators](/language/operators/#bitwise-rarely-needed).

{% include test-script.html bundle="engine-limitations--known-bugs" chapter="bitwise-negative-operand-throws" %}

---

## Bitwise NOT (~) Returns a Constant {#bitwise-not-broken}

**Severity: High** — silently wrong result, no error raised

`~x` never computes `-(x + 1)` in the SFMC Jint engine. `~0`, `~1`, `~2`, `~5` and `~255` all return the same constant `1.84467440737096e+19` (2<sup>64</sup>) — runtime-verified. Unlike the other bitwise operators this fails **silently**, so `~5 === -6` is `false` and even `~5 < 0` is `false`.

```javascript
~5;          // 1.84467440737096e+19 — expected -6
~5 === -6;   // false
~5 < 0;      // false
-(5 + 1);    // -6 — use this instead
```

Never use `~indexOf(…)` as a truthiness idiom; compare against `-1` explicitly. See [Operators](/language/operators/#bitwise-rarely-needed).

{% include test-script.html bundle="engine-limitations--known-bugs" chapter="bitwise-not-broken" %}

---

## The in Operator Is Unreliable {#in-operator-unreliable}

**Severity: High** — silent wrong results in property-existence checks

The `in` operator does not produce a usable boolean in the SFMC Jint engine. Its result has `typeof` `"undefined"` — it is neither `=== true` nor `=== false` — so it cannot be stored, compared, or stringified. Used directly as an `if` condition it is also **wrong**: an absent key on an empty object takes the `true` branch (runtime-verified false positive). Use `typeof obj[key] != "undefined"` (or `hasOwnProperty` for own properties only) instead.

```javascript
var empty = {};
var r = ("zzz" in empty);
typeof r;                             // "undefined" — not a boolean
if ("zzz" in empty) { /* TAKEN */ }   // WRONG — the key does not exist

typeof empty["zzz"] != "undefined";   // false — use this instead
empty.hasOwnProperty("zzz");          // false — own properties only
```

See [Reflection](/ecmascript-builtins/reflection/#reflect) and [Keyed Collections](/ecmascript-builtins/keyed-collections/#map).

{% include test-script.html bundle="engine-limitations--known-bugs" chapter="in-operator-unreliable" %}

---

## TriggeredSend.Add Has No Working Invocation {#triggeredsend-add-no-working-invocation}

**Severity: High** — the documented way to create a triggered send definition never succeeds

`TriggeredSend.Add(properties)` is officially documented and the name resolves at runtime (`typeof TriggeredSend.Add` is `"function"`), but **no working invocation was found**. Every call throws the plain string `Error adding TSD.`, and `TriggeredSend.LastMessage` afterwards is `An error occurred when attempting to evaluate a SetObjectProperty function call. See inner exception for details.` — including flat-only payloads, where `TriggeredSend.LastErrorCode` is left `undefined` rather than a numeric code. A string argument or a two-argument call also throws `Error adding TSD.` (the `Invalid cast from 'Char' to 'Double'.` cast still appears on `<TriggeredSendInstance>.Update("x")`, not on these Add forms).

Payload shapes swept without a single success: the nested SOAP shape, the documented flat shape (`EmailID`, `ListID`, `SendClassificationID`), dotted keys (`"Email.ID"`), scalar-only payloads, typed Core Library objects from `Email.Init()` / `List.Init()` / `SendClassification.Init()`, and the CLR object returned by `TriggeredSend.Retrieve` with a mutated `CustomerKey`.

```javascript
// ❌ throws the STRING "Error adding TSD." for every payload shape
var tsd = TriggeredSend.Add({
    CustomerKey: "my_tsd", Name: "my_tsd",
    Email: { ID: 769268 }, List: { ID: 72164 },
    SendClassification: { CustomerKey: "Default Transactional" }
});

// ✅ the identical payload via WSProxy succeeds
var api = new Script.Util.WSProxy();
var res = api.createItem("TriggeredSendDefinition", {
    CustomerKey: "my_tsd", Name: "my_tsd",
    Email: { ID: 769268 }, List: { ID: 72164 },
    SendClassification: { CustomerKey: "Default Transactional" },
    TriggeredSendType: "Continuous", FromName: "Sender", FromAddress: "me@example.com",
    EmailSubject: "Subject", IsWrapped: true
});
// res.Status === "OK", ErrorCode 0, StatusMessage "TriggeredSendDefinition created"
var tsd = TriggeredSend.Init("my_tsd");
```

The definition created through WSProxy then publishes, starts, sends, pauses, and updates normally through the Core Library instance methods.

**Works correctly:** [WSProxy `createItem`](/wsproxy/createitem/), then [`TriggeredSend.Init`](/core-library/triggeredsend/#init). See also [Differs from Official Docs](/engine-limitations/differs-from-docs/#triggeredsend-add).

{% include test-script.html bundle="engine-limitations--known-bugs" chapter="triggeredsend-add-no-working-invocation" %}

---

## &lt;PortfolioInstance&gt;.Update Has No Working Invocation {#portfolioinstance-update-no-working-invocation}

**Severity: Medium** — the documented way to edit a portfolio item never succeeds

`<PortfolioInstance>.Update(properties)` is officially documented and resolves at runtime, but **no working invocation was found** — while `Init`, `Add`, `Retrieve` and `Remove` all succeed on the very same item. Every attempt either returned the plain string `Error` or threw `Error Updating Portfolio`, and the stored record never changed.

Shapes swept without a single success: instances from `Init(CustomerKey)` and from `Init(ObjectID)`; single-field payloads (`{DisplayName}`, `{Description}`); payloads repeating the identifying fields (`{CustomerKey, DisplayName, CategoryID}`); payloads carrying the `ObjectID`; the full `Add`-shaped payload including `FileName` + `FileLocation`; an array-wrapped payload; and a no-op update writing the current `DisplayName` back onto a pre-existing (non-probe) item. There is no static `Portfolio.Update` either — that identifier is `undefined`.

```javascript
Platform.Load("core", "1.1.5");

// ❌ returns "Error" (or throws "Error Updating Portfolio") for every payload shape
var portObj = Portfolio.Init("myPortfolioCK");
var status = portObj.Update({ DisplayName: "Updated name" });

// ✅ delete and re-create instead
Portfolio.Init("myPortfolioCK").Remove();
Portfolio.Add({
    DisplayName: "Updated name",
    CustomerKey: "myPortfolioCK",
    CategoryID: 12345,
    FileName: "logo.png",
    FileLocation: "https://www.example.com/logo.png"
});
```

`Portfolio` is a retired **Classic Content** feature in any case — for new work use the Content Builder Asset REST endpoints instead.

**Works correctly:** [`<PortfolioInstance>.Remove()`](/core-library/portfolio/#instance-remove) followed by [`Portfolio.Add()`](/core-library/portfolio/#add). See also [Differs from Official Docs](/engine-limitations/differs-from-docs/#portfolioinstance-update).

{% include test-script.html bundle="engine-limitations--known-bugs" chapter="portfolioinstance-update-no-working-invocation" %}

---

## &lt;ContentAreaObjInstance&gt;.Update Creates a Content Area When It Fails {#contentareaobjinstance-update-creates-ghost}

**Severity: Medium** — a failed update silently leaves a new, empty record behind

Calling [`<ContentAreaObjInstance>.Update(properties)`](/core-library/contentareaobj/#instance-update) on an instance whose external key does not resolve returns the plain string `"Error"` — and **still creates an empty content area under that key**. The failure is therefore not a no-op: repeated failed updates accumulate junk records that only an explicit `Remove` clears.

[`<ContentAreaObjInstance>.Remove()`](/core-library/contentareaobj/#instance-remove) fails cleanly on the same unbound key: it returns `"Error"` and creates nothing.

```javascript
Platform.Load("core", "1.1.1");

// ❌ returns "Error" — but a new, empty content area now exists under that key
var status = ContentAreaObj.Init("keyThatDoesNotExist").Update({ Name: "New name" });

// ✅ confirm the key resolves first
var rows = ContentAreaObj.Retrieve({
    Property: "CustomerKey",
    SimpleOperator: "equals",
    Value: "keyThatDoesNotExist"
});
if (rows && rows.length) {
    ContentAreaObj.Init("keyThatDoesNotExist").Update({ Name: "New name" });
}
```

`ContentAreaObj` is a retired **Classic Content** feature in any case — for new work use the Content Builder Asset REST endpoints instead.

{% include test-script.html bundle="engine-limitations--known-bugs" chapter="contentareaobjinstance-update-creates-ghost" %}

---

## &lt;DataExtensionInstance&gt;.Fields.UpdateSendableField Reports "OK" for a No-Argument Call {#dataextensionfields-updatesendablefield-false-ok}

**Severity: Low** — a call that changes nothing reports success

[`<DataExtensionInstance>.Fields.UpdateSendableField(deFieldName, subscriberField)`](/core-library/dataextension-fields/#instance-fields-updatesendablefield) returns the string `"Error"` only when the **data extension field is unknown** — a single-argument call or an unknown subscriber attribute against a *valid* field still returns `"OK"` and applies the mapping (defaulting the missing attribute). But calling it with **no arguments at all** also returns `"OK"`, while leaving the existing sendable mapping untouched.

A `"OK"` return therefore does not prove a mapping was applied. Pass both arguments explicitly, and read the mapping back through the SOAP API (`DataExtension.SendableDataExtensionField.Name`) when the result matters.

```javascript
Platform.Load("core", "1.1.5");
var de = DataExtension.Init("sendableDataExtension");

// ❌ returns "OK" — but nothing changed
var status = de.Fields.UpdateSendableField();

// ✅ both arguments, and a real change
var status = de.Fields.UpdateSendableField("DifferentSubKey", "Subscriber Key");
```

{% include test-script.html bundle="engine-limitations--known-bugs" chapter="dataextensionfields-updatesendablefield-false-ok" %}

---

## List.Subscribers.Retrieve EmailAddress Filter Returns Empty {#list-subscribers-retrieve-emailaddress-filter}

**Severity: Medium** — filter looks valid but always misses

[`<ListInstance>.Subscribers.Retrieve(filter)`](/core-library/list-subscribers/#instance-subscribers-retrieve) accepts a WSProxy-style filter. Filtering on `SubscriberKey` returns the membership row, but the same filter with `Property: "EmailAddress"` returns an empty array even when that email is on the list.

```javascript
Platform.Load("core", "1.1.5");
var list = List.Init("myList");

// ❌ always length 0, even when the subscriber is on the list
var byEmail = list.Subscribers.Retrieve({
    Property: "EmailAddress",
    SimpleOperator: "equals",
    Value: "person@example.com"
});

// ✅ filter on SubscriberKey
var byKey = list.Subscribers.Retrieve({
    Property: "SubscriberKey",
    SimpleOperator: "equals",
    Value: "person@example.com"
});
```

{% include test-script.html bundle="engine-limitations--known-bugs" chapter="list-subscribers-retrieve-emailaddress-filter" %}

---

## List.Subscribers.Update String Form Fails When Keys Differ {#list-subscribers-update-string-vs-object}

**Severity: Medium** — documented string form silently fails

[`<ListInstance>.Subscribers.Update(emailAddress, status)`](/core-library/list-subscribers/#instance-subscribers-update) accepts a bare email string **or** `{ EmailAddress, SubscriberKey }`. When `SubscriberKey` differs from `EmailAddress`, the string form returns `"Error"` and leaves Status unchanged. The object form succeeds.

```javascript
Platform.Load("core", "1.1.5");
var list = List.Init("myList");

// ❌ returns "Error" when SubscriberKey != EmailAddress
list.Subscribers.Update("person@example.com", "Unsubscribed");

// ✅ pass both identifiers
list.Subscribers.Update(
    { EmailAddress: "person@example.com", SubscriberKey: "custom-key" },
    "Unsubscribed"
);
```

{% include test-script.html bundle="engine-limitations--known-bugs" chapter="list-subscribers-update-string-vs-object" %}

## Script.Util.HttpGet Returns No Response Metadata {#script-util-httpget-no-response-metadata}

**Severity: Medium** — documented response properties are never populated

[`Script.Util.HttpGet`](/http/script-util-httpget/) returns the same `HttpResponseInstance` shape as [`Script.Util.HttpRequest`](/http/script-util-httprequest/), but `contentType` and `encoding` always come back empty and a `for..in` over `headers` yields no real entries. The identical request through `Script.Util.HttpRequest` returns all of them. `statusCode`, `returnStatus` and `content` are unaffected.

```javascript
// ❌ HttpGet — metadata is empty, header enumeration yields nothing
var get = new Script.Util.HttpGet("https://example.com/data.json").send();
Write(get.contentType); // ""
for (var a in get.headers) { Write(a); } // only the synthetic "[prototype, ]" entry

// ✅ HttpRequest — same URL, full metadata and headers
var req = new Script.Util.HttpRequest("https://example.com/data.json");
req.method = "GET";
var resp = req.send();
Write(resp.contentType); // "application/json; charset=utf-8"
for (var b in resp.headers) { Write(b); } // "[Content-Type, application/json; charset=utf-8]", ...
```

{% include test-script.html bundle="engine-limitations--known-bugs" chapter="script-util-httpget-no-response-metadata" %}
