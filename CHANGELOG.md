# Changelog

Every release of apogee-validation, newest first. Each is a `vX.Y.Z` tag with a GitHub
release carrying its section; the `grav` line in `grav.toml` says which
compiler versions it builds with.

## Unreleased

## 0.6.0 (2026-12-29)

### Requirements

- Needs grav 1.25.0 or later.

### Changed

- `date_format` asks `DateTime.tryParse` instead of catching an exception: a value that does not
  fit costs about 1,500 fewer instructions. What passes is the same.

## 0.5.0 (2026-12-29)

### Requirements

- Needs grav 1.24.0 or later, for variadic methods.

### Added

- The values written out, beside the forms that take an array: `Rule.in("admin",
  "editor")`, `isIn`, `notIn`, `oneOf`, `FileRule.types/extensions/mimeTypes`,
  `ValidatedInput.only/except` and `MessageBag.hasAny`.
- `bench/validation.grav`: benchmarks.

### Changed

- A rule string (`"required|email|max:255"`) is parsed once, its regular expression
  compiled once, and shared by every request after: a form of seven fields validates in
  under half the time. `distinct` and `in_array` read the list once, not once an element.

### Fixed

- `not_regex:` in a rule string was read as two rules, "not_" and `regex:`, and threw.

## 0.4.0 (2026-12-18)

### Security

- `image`, `mimes`, `extensions`, `mimetypes` and `FileRule` look at the file's bytes.
  They took the client's word before (its file name, its `Content-Type`), so an SVG with
  a script in it passed as `image/png`. `mimes` and `image` want the name and the bytes
  both to say an allowed type; a type whose bytes do not show it (`txt`, `csv`) still
  goes by the name. (apogee-view issue #3, reported by @Steiner-254.)
- **Breaking:** `image` and `FileRule.image()` no longer accept SVG, which can hold
  scripts: write `image:allow_svg` or `FileRule.image(true)` to accept it.

### Requirements

- Needs grav 1.17.0 or later and apogee-http 0.5.0.

## 0.3.0 (2026-12-15)

- **`RequestData`**: a request's input as a typed object a controller action takes,
  validated by its fields' types and their `@Rules`/`@Each` decorators, with
  `given(field)` and `applyTo(model)` for partial updates.
- **`FormRequest.into::<T>()`**: the validated input as an object of any class.

## 0.2.2 (2026-12-09)

- Needs grav 1.15.0 or later: with 1.14, the standard library's `Pool` and
  `Locale` hid names of the packages' own.
- The library imports what it uses from other packages by name
  (`import { A, B } from "pkg"`), so a name a dependency adds in a later
  release cannot change what this package means (`grav lint`'s
  `explicit-imports`). Some checks read more plainly (`xs.isEmpty()`).
- Dependencies moved to their new releases: apogee-container 0.2.1, apogee-http 0.3.1, apogee-routing 0.3.1.

## 0.2.1 (2026-11-25)

### Dependencies

- Uses apogee-http 0.3.0, apogee-routing 0.3.0 (from their GitHub tags).

## 0.2.0 (2026-11-20)

### Requirements

- Needs grav 1.9.0 or later, and uses the 0.2.0 releases of the packages it
  depends on.

## 0.1.0 (2026-11-19)

The first tagged release. Needs grav 1.7.0 or newer.

Validation for [Apogee](https://github.com/venomous-maker): a validator with Laravel's rules and messages (and a few more), wildcard fields, conditional rules, rule objects and closures, the database's `unique`/`exists`, files and image dimensions, errors that render themselves, `req.validate()`, and form requests that authorize and validate before a controller runs.
