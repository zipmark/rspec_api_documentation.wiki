# Changes

## Latest

## 6.1.0

* backward compatibility to use json or JSON in format configuration, [pull request](https://github.com/zipmark/rspec_api_documentation/pull/399)
* Fixes API Blueprint route's always grouping, [pull request](https://github.com/zipmark/rspec_api_documentation/pull/400)

## 6.0.0

* Recognize JSON API response as JSON, [pull request](https://github.com/zipmark/rspec_api_documentation/pull/367)
* Parameters accept a value option for fixed values, [pull request](https://github.com/zipmark/rspec_api_documentation/pull/369)
* Fixes undefining client_method when set to the same client_method, [pull request](https://github.com/zipmark/rspec_api_documentation/pull/372)
* Remove special chars from dirnames, [pull request](https://github.com/zipmark/rspec_api_documentation/pull/378)
* Fix API blueprint documentation, [pull request](https://github.com/zipmark/rspec_api_documentation/pull/373)
* Change extension for Markdown from .markdown to .md, [pull request](https://github.com/zipmark/rspec_api_documentation/pull/366)
* Change Json classnames to JSON, [pull request](https://github.com/zipmark/rspec_api_documentation/pull/359)
* Add index template and api explanation for Slate formatter, [pull request](https://github.com/zipmark/rspec_api_documentation/pull/375)
* Slate resource explanation, [pull request](https://github.com/zipmark/rspec_api_documentation/pull/379)
* Add OpenAPI Specification support (Version 2.0), [pull request](https://github.com/zipmark/rspec_api_documentation/pull/347)
* API Blueprint view object respects required: false for parameters now, [pull request](https://github.com/zipmark/rspec_api_documentation/pull/388)
* Documentation obromios, [pull request](https://github.com/zipmark/rspec_api_documentation/pull/387)

## 5.1.0

* Allow skipping documentation for a whole spec, [pull request](https://github.com/zipmark/rspec_api_documentation/pull/351)
* Add common api description before resources sections (closes #354), [pull request](https://github.com/zipmark/rspec_api_documentation/pull/356)
* Fix integer as header value, [pull request](https://github.com/zipmark/rspec_api_documentation/pull/349)
* Don't evaluate original parameter name when custom method is provided , [pull request](https://github.com/zipmark/rspec_api_documentation/pull/352)

## 5.0.0

* Use tables to represent markdown response fields, [pull request](https://github.com/zipmark/rspec_api_documentation/pull/318)
* Use direct path to rake file, [pull request](https://github.com/zipmark/rspec_api_documentation/pull/332)
* Turn off URL globbing parser for curl get requests, [pull request](https://github.com/zipmark/rspec_api_documentation/pull/335)
* Fixes example: incompatibility with Ruby >= 2.4 (Integer unification), [pull request](https://github.com/zipmark/rspec_api_documentation/pull/336)
* Clean out uploaded data from arrays, [pull request](https://github.com/zipmark/rspec_api_documentation/pull/310)
* Fix Slate template, [pull request](https://github.com/zipmark/rspec_api_documentation/pull/346)
* Adds API Blueprint, [pull request](https://github.com/zipmark/rspec_api_documentation/pull/313)

## 4.9.0

* Feature/slate generator tweaks, [pull request](https://github.com/zipmark/rspec_api_documentation/pull/287)
* Another attempt at adding explanations to resources, [pull request](https://github.com/zipmark/rspec_api_documentation/pull/269)
* Use tables to represent markdown parameters, [pull request](https://github.com/zipmark/rspec_api_documentation/pull/265)
* Ignore case sensitivity when filtering headers, [pull request](https://github.com/zipmark/rspec_api_documentation/pull/274)
* Custom parameter method, [pull request](https://github.com/zipmark/rspec_api_documentation/pull/312)
* Remove all windows-illegal characters from filenames, [pull request](https://github.com/zipmark/rspec_api_documentation/pull/300)
* Make SlateWriter output cURL cmd in separate tab, [pull request](https://github.com/zipmark/rspec_api_documentation/pull/295)
* Escape query_strings in DSL , [pull request](https://github.com/zipmark/rspec_api_documentation/pull/297)
* Fix formatting of nested response_field scopes, [pull request](https://github.com/zipmark/rspec_api_documentation/pull/291)
* Rely on tilde versioning for rspec, [pull request](https://github.com/zipmark/rspec_api_documentation/pull/260)

## 4.8.0

* Update license, [pull request](https://github.com/zipmark/rspec_api_documentation/pull/266)
* remove json as a runtime dependency, [pull request](https://github.com/zipmark/rspec_api_documentation/pull/278)
* Add a writer for Slate, [pull request](https://github.com/zipmark/rspec_api_documentation/pull/282)

## 4.7.0
* JSON Content-Type matcher is more inclusive, [pull request](https://github.com/zipmark/rspec_api_documentation/pull/242)
* rename config post_body_formatter to be request_body_formatter, [pull request](https://github.com/zipmark/rspec_api_documentation/pull/244)
* Pass rspec the right --order option (`default` or `defined`), [pull request](https://github.com/zipmark/rspec_api_documentation/pull/245)
* Allow Class Resources, call `#to_s` for defined resource_name, [pull request](https://github.com/zipmark/rspec_api_documentation/pull/238)
* Ensure that DIRECTORY_MAPPINGS is available, [pull request](https://github.com/zipmark/rspec_api_documentation/pull/257)

## 4.6.0

* infer response_field description from name + scope, [pull request](https://github.com/zipmark/rspec_api_documentation/pull/226)
* Fix Content-Type Header, [pull request](https://github.com/zipmark/rspec_api_documentation/pull/240)

## 4.5.0

* added 'route' url and http 'method' for all JsonIndex examples, [pull request](https://github.com/zipmark/rspec_api_documentation/pull/210)
* `disable_dsl_*` methods documentation
* Ability to set nested scopes, [pull request](https://github.com/zipmark/rspec_api_documentation/pull/221)
* Remove ASCII_8BIT encoded data from response body
* Pretty print JSON in response body
* Set value of nested params, [pull request](https://github.com/zipmark/rspec_api_documentation/pull/224)
* Infer parameter description from scope, [pull request](https://github.com/zipmark/rspec_api_documentation/pull/225)
* Only load railtie if `Rails::Railtie` is defined, [pull request](https://github.com/zipmark/rspec_api_documentation/pull/231)

## 4.4.0

* Fix for `#to_json` on empty hash creating bad params payload, [pull request](https://github.com/zipmark/rspec_api_documentation/pull/184)
* extra_params use Hash#deep_merge! instead of merge, [pull request](https://github.com/zipmark/rspec_api_documentation/pull/182)
* Show headers section only if the associated string is present, [pull request](https://github.com/zipmark/rspec_api_documentation/pull/170)
* Remove explanation escaping, [pull request](https://github.com/zipmark/rspec_api_documentation/pull/174)
* Add explanation method to documentation, [pull request](https://github.com/zipmark/rspec_api_documentation/pull/172)
* Add acceptance to RSpec::Rails::DIRECTORY_MAPPINGS, [pull request](https://github.com/zipmark/rspec_api_documentation/pull/169)
* Remove `<p>` style from default stylesheet, [pull request](https://github.com/zipmark/rspec_api_documentation/pull/173)
* ClientBase#clean_out_uploaded_data
* Configuration for disabling the `status` DSL
* Allow resource name be a Class, [pull request](https://github.com/zipmark/rspec_api_documentation/pull/190)
* Remove leading slashes from dirname, [pull request](https://github.com/zipmark/rspec_api_documentation/pull/191)
* headers ending in "id" are displayed correctly, [pull request](https://github.com/zipmark/rspec_api_documentation/pull/197)
* Test against latest ruby and rspec 3.x, [pull request](https://github.com/zipmark/rspec_api_documentation/pull/200)
* Add bundler gem tasks, [pull request](https://github.com/zipmark/rspec_api_documentation/pull/201)

# 4.3.0
* Fix required css style, [pull request](https://github.com/zipmark/rspec_api_documentation/pull/163)
* encoding request_body to utf-8 for Chinese post params, [pull request](https://github.com/zipmark/rspec_api_documentation/pull/164)
* Make DSL work with config.disable_monkeypatching!, [pull request](https://github.com/zipmark/rspec_api_documentation/pull/166)
* Add HttpTestClient, [pull request](https://github.com/zipmark/rspec_api_documentation/pull/131)

# 4.2.0
* Ensure response_body is escaped in html_example template, [pull request](https://github.com/zipmark/rspec_api_documentation/pull/148)
* Add basic stylesheet to generated HTML, [pull request](https://github.com/zipmark/rspec_api_documentation/pull/150)
* Don't generate JSON if `raw_post` is defined, [pull request](https://github.com/zipmark/rspec_api_documentation/pull/156)
* Remove rspec version strictness, [pull request](https://github.com/zipmark/rspec_api_documentation/pull/159)

## 4.1.0
* Set a default post body formatter, [pull request](https://github.com/zipmark/rspec_api_documentation/pull/142)
* Use Rack::Utils.parse_nested_query instead of a custom implementation, [issue](https://github.com/zipmark/rspec_api_documentation/issues/140)

## 4.0.0
* Set gem version requirements in the gemspec
* Upgrade to rspec 3, [pull request](https://github.com/zipmark/rspec_api_documentation/pull/133)
* Support non-ascii characters in description, [pull request](https://github.com/zipmark/rspec_api_documentation/pull/137)
* Add response_field DSL, [pull request](https://github.com/zipmark/rspec_api_documentation/pull/137)

## 3.1.0
* Restrict to rspec version 2.x
* Markdown format, [pull request](https://github.com/zipmark/rspec_api_documentation/pull/120)

## 3.0.0
* Add config options `#response_headers_to_include` and `#request_headers_to_include`, [pull request](https://github.com/zipmark/rspec_api_documentation/pull/118)
* Fix cURL generation when nil headers are passed, [pull request](https://github.com/zipmark/rspec_api_documentation/pull/119)
* Add license to gemspec, [pull request](https://github.com/zipmark/rspec_api_documentation/pull/115)
* Rake task to generate docs in same order as specs, [pull request](https://github.com/zipmark/rspec_api_documentation/pull/114)
* Pull out a cURL user when using basic auth, [pull request](https://github.com/zipmark/rspec_api_documentation/pull/108), [pull request](https://github.com/zipmark/rspec_api_documentation/pull/110)
* Fix uploaded data breaking docs generation, [issue](https://github.com/zipmark/rspec_api_documentation/issues/39)
* Strip out non ascii characters in generated documentation, [issue](https://github.com/zipmark/rspec_api_documentation/pull/93)
* All writers inherit from base writer, [pull request](https://github.com/zipmark/rspec_api_documentation/pull/97)
* Add writer that appends to generated documentation instead of completely overwriting, [pull request](https://github.com/zipmark/rspec_api_documentation/pull/97)
* Require ruby 2.0.0 to pass on travis
* No longer require webmock unless you're using OAuth2MACClient
* Escape cURL header values, [issue](https://github.com/zipmark/rspec_api_documentation/issues/101)
* Allow cURL header filtering, [issue](https://github.com/zipmark/rspec_api_documentation/issues/42)
* Remove ruby 1.9.2 support on travis
* Decode HTTP Basic Authentication header and generate cURL example command with username and password, [pull request](https://github.com/zipmark/rspec_api_documentation/pull/108)

## 2.0.0
* Remove deprecated DSL methods
* Add in textile writer, [pull request](https://github.com/zipmark/rspec_api_documentation/pull/83)
* Allow `parameter` to not be call for extra parameters to work, [pull request](https://github.com/zipmark/rspec_api_documentation/pull/87)
* Set headers in example level, [issue](https://github.com/zipmark/rspec_api_documentation/issues/86)

## 1.1.0
* Update minimum RSpec to 2.14
* Deprecate `required_parameters` for `:require => true` options on `parameter` calls
* Deprecate `scope_parameters` for `:scope => 'scope'` options on `parameter` calls
* Move default folder to `doc/api`, [issue](https://github.com/zipmark/rspec_api_documentation/issues/81)

## 1.0.0
* Remove assets, [pull request](https://github.com/zipmark/rspec_api_documentation/pull/66)
* Move writers into RspecApiDocumentation::Writers namespace
* Remove unknown class Examplegroup, [pull request](https://github.com/zipmark/rspec_api_documentation/pull/68)
* Fixed: If only the exclusion filter was set then it was ignored
* Better format of cURL headers, [issue](https://github.com/zipmark/rspec_api_documentation/issues/70)
* Generate nicer JSON, [pull request](https://github.com/zipmark/rspec_api_documentation/pull/75)


## 0.9.2
* Add deprecation notices for Wurl and notice for assets being removed in HTML output.

## 0.9.1
* Update cURL output for HEAD and PATCH

## 0.9.0
* Letting a header, [example](https://github.com/zipmark/rspec_api_documentation/commit/bcf93786fb74218585f4fa15a7d1727a4d826902#L1R439)
* Serialize arrays and hashes properly, [pull request](https://github.com/zipmark/rspec_api_documentation/pull/51)
* Fix for do_request and extra parameters containing path params and query string params, [pull request](https://github.com/zipmark/rspec_api_documentation/pull/53)
* Fix curl output, [pull request](https://github.com/zipmark/rspec_api_documentation/pull/60)
* Add route and method to outputted JSON, [pull request](https://github.com/zipmark/rspec_api_documentation/pull/61)
* Allow nil params, [pull request](https://github.com/zipmark/rspec_api_documentation/pull/62)

## 0.8.0
* Add an empty space between multiple responses in combined text writer
* Writer for IODocs [thanks [areina](http://github.com/areina)]
* Support multibyte descriptions [thanks [mataki](http://github.com/mataki)]

## 0.7.1
* Fix flipped request and response keys in template

## 0.7.0
* Combined text writer for Raddocs
* Added `api_name` configuration, which affects the HTML output.
* Added `response_status` alias to `status` if you have status as a variable in a spec
* Removed passing headers into ClientBase, you set headers via the DSL `header "Accept", "application/json"`, see [#36](https://github.com/zipmark/rspec_api_documentation/pull/36)
  * If you are subclassing any client base and overriding the headers call, it now accepts a fourth parameter, `headers`, that are the headers based on the specs.
* url_prefix now has a leading `/` and no trailing `/`

## 0.6.0
* Added wURL - Thanks [TildeWill](https://github.com/TildeWill)
  * Use the WurlWriter to try it out

## 0.5.2
* Split out DSL into multiple source files
* Update for latest rspec

## 0.5.1
* Bug fixes around requiring dependencies

## 0.5.0
* Remove Rack::Test hard dependency
* JSON keys in a request changed:
  * method -> request_method
  * route -> request_path
* TestClient became RackTestClient in removing Rack::Test
* OAuth2MACClient added, currently only supports client credentials
* last_response was hidden, use one of the following methods to access responses data
  * response_headers
  * status
  * response_body
* helper methods added for asserting on callbacks
  * request_method
  * request_headers
  * request_body