# FFI YAJL

[![Unit Test](https://github.com/chef/ffi-yajl/actions/workflows/unit-test.yml/badge.svg?branch=main)](https://github.com/chef/ffi-yajl/actions/workflows/unit-test.yml) [![Gem Version](https://badge.fury.io/rb/ffi-yajl.svg)](https://badge.fury.io/rb/ffi-yajl)

ffi-yajl is a Ruby adapter for the [yajl](http://lloyd.github.io/yajl/) JSON parser/generator library. ffi-yajl supports multiple Ruby C extension mechanisms, including both MRI native extensions and FFI in order to be compatible with as many Ruby implementations as possible while providing good performance where possible.

## Requirements

- Ruby 3.1 or later
- A C compiler and `make`, to build the native extensions

CI tests Linux and Windows. Other Unix-like platforms, such as macOS, should work but are not tested in CI.

## How to Install

Install from the command line:

```shell
gem install ffi-yajl
```

Or add it to your Gemfile:

```ruby
gem "ffi-yajl"
```

### Building through Omnibus

If the preinstalled ffi-yajl and libyajl2 gem versions don't match the versions bundled with the project you're building (e.g., Chef), the build may fail with:

`cannot find -lyajldll: No such file or directory`

As a short-term fix, run `gem uninstall -I libyajl2` before the failing `bundle install`.

## Basic Usage

Start by requiring it:

```ruby
require "ffi_yajl"
```

You can encode and parse with class objects:

```ruby
options_hash = {}
json = FFI_Yajl::Encoder.encode({ "foo" => ["bar", "baz"] }, options_hash)
hash = FFI_Yajl::Parser.parse(json, options_hash)
```

Or you can be more object oriented:

```ruby
options_hash = {}
encoder = FFI_Yajl::Encoder.new(options_hash)
json = encoder.encode({ "foo" => ["bar", "baz"] })
parser = FFI_Yajl::Parser.new(options_hash)
hash = parser.parse(json)
```

The parser accepts a string or an IO object. Invalid input raises `FFI_Yajl::ParseError`, and data that can't be encoded raises `FFI_Yajl::EncodeError`.

## Parser Options

- `:symbolize_keys` (default = false): JSON keys are parsed into symbols instead of strings.
- `:symbolize_names` (default = false): Alias for `:symbolize_keys`.
- `:allow_comments` (default = true): Accepts JavaScript-style comments in the input. Set to false to raise an exception on comments.
- `:check_utf8` (default = true): Will raise an exception if the input contains invalid UTF-8. Set to false to skip the check.
- `:dont_validate_strings` (default = false): The inverse of `:check_utf8`. Setting both options to the same value raises an `ArgumentError`.
- `:allow_trailing_garbage` (default = false): Ignores any content after the first complete JSON value instead of raising an exception.
- `:allow_multiple_values` (default = false): Does not raise an exception when the input contains more than one top-level value.
- `:allow_partial_values` (default = false): Does not raise an exception when the input ends before the JSON is complete. The result may be missing data.
- `:unique_key_checking` (default = false): Will raise an exception if keys are repeated in hashes in the input JSON. Without this, repeated keys will silently replace the previous key.

## Encoder Options

- `:pretty` (default = false): Produces more human readable 'pretty' output.
- `:indent` (default = two spaces): The string used for each level of indentation. Only applies when `:pretty` is true.
- `:validate_utf8` (default = true): Will raise an exception when trying to encode strings that are invalid UTF-8. When set to false this still will produce valid UTF-8 JSON but will replace invalid characters.

## Forcing FFI or C Extension

You can set the environment variable `FORCE_FFI_YAJL` to `ext` or `ffi` to control if the C extension or FFI bindings are used. By default the C extension is used, falling back to FFI if it can't be loaded. JRuby uses FFI by default.

The FFI bindings need the [ffi](https://rubygems.org/gems/ffi) gem, which is not installed as a dependency of ffi-yajl. If you use them, add `ffi` to your Gemfile.

## Yajl Library Packaging

This library prefers to use the embedded yajl 2.x C library packaged in the libyajl2 gem. In order to use the operating system yajl library (which must be yajl 2.x) the environment variable `USE_SYSTEM_LIBYAJL2` can be set before installing or bundling libyajl2. This will force the libyajl2 gem to skip compiling its embedded library and the ffi-yajl gem will fallback to using the system yajl library.

## No JSON Gem Compatibility Layer

This library does not offer a feature to patch `#to_json` methods into all the ruby classes similarly to the JSON gem or yajl-ruby's `yajl/json_gem` compatibility API. The differences in encoding between the JSON gem and the Yajl C library can produce different output on different systems and makes testing brittle. Such a feature will not be included. It was removed in this pull request and could be easily extracted to its own gem (we have no interest in maintaining that gem):

<https://github.com/chef/ffi-yajl/pull/47/files>

## Why This Instead of X?

yajl is the only JSON library we've found that has error messages that meet our requirements. The stdlib json gem and oj (at the time we started this project) have error messages like "invalid token at byte 1234," which are probably fine for server use, but in [chef](https://github.com/chef/chef) we frequently deal with user-written JSON documents, which means we need a good user experience when encountering malformed JSON.

We previously used brianmario's [yajl-ruby](https://github.com/brianmario/yajl-ruby) project, but we wanted to be able to fallback to using FFI bindings to the C code (so we could support non-MRI rubies) and we also needed some bug fixes in yajl2, but the maintainer wasn't able to devote enough time to the project to make these updates in a timeframe that worked for us.

## Development

```shell
bundle install
bundle exec rake compile # build the C extensions
bundle exec rake spec    # run the specs against both FFI and the C extension
bundle exec rake style   # run Cookstyle
```

See [CONTRIBUTING.md](./CONTRIBUTING.md) for how to contribute.

## Thanks

This was initially going to be a clean rewrite of an ffi ruby wrapper around yajl2, but as it progressed more and more code was pulled in from brianmario's existing yajl-ruby gem, particularly all the c extension code, lots of specs and the benchmarks. And the process of writing this would have been much more difficult without being able to draw heavily from already solved problems in yajl-ruby.

## License

Given that this draws heavily from the yajl-ruby sources, and could be considered a derivative work, the MIT License from that project has been preserved and this source code has deliberately not been dual licensed under Chef's typical Apache License. See the [LICENSE](./LICENSE) file in this project.

## Copyright

See [COPYRIGHT.md](./COPYRIGHT.md).
