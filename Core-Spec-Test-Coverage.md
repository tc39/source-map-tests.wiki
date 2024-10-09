# Consumer / validator tests

* Explicitly not tested
  - Source map being an invalid JSON document (depending on the implementation, this may only test the test harness itself, rather than any interesting properties about the tool)

* Encoding
  - Base64 VLQ
    * VLQs should decode correctly
      - [X] A VLQ with a non-base64 character will fail to decode. ([test](../blob/main/resources/invalid-vlq-non-base64-char.js.map))
      - [X] A VLQ with one digit and no continuation digits should decode. ([test](../blob/main/resources/vlq-valid-single-digit.js.map))
      - [X] A negative VLQ with the sign bit set to 1 should decode. ([test](../blob/main/resources/vlq-valid-negative-digit.js.map))
      - [X] A VLQ with non-zero continuation bits (and more than one digit) should decode. ([test](../blob/main/resources/vlq-valid-continuation-bit-present-1.js.map))
      - [X] A VLQ with a non-zero continuation bit with no further digits should fail to decode. ([test](../blob/main/resources/invalid-vlq-missing-continuation.js.map))
      - [X] A VLQ should decode with the correct order of digits (least to most significant). (tested indirectly by other VLQ tests)
      - [x] A long VLQ with many trailing zero digits will decode. ([test](../blob/main/resources/valid-mapping-large-vlq.js.map))
    * [x] A VLQ exceeding the 32-bit size limit is invalid. ([test](../blob/main/resources/invalid-mapping-segment-original-column-too-large.js.map))
    * [x] A VLQ at exactly the 32-bit size limit should be decoded (positive and negative). ([test](../blob/main/resources/valid-mapping-boundary-values.js.map))
* Basic format
  - `version` field
    * [X] Must be present ([test](../blob/main/resources/version-missing.js.map))
    * [X] Must be a number ([test](../blob/main/resources/version-not-a-number.js.map))
    * [X] Must be 3 ([test](../blob/main/resources/version-too-high.js.map))
  - `file` field
    * [X] Optional, allow missing (many tests)
    * [X] Must be a string ([test](../blob/main/resources/file-not-a-string-1.js.map))
  - `sourceRoot` field
    * [X] Optional, allow missing (many tests)
    * [X] Must be a string ([test](../blob/main/resources/source-root-not-a-string-1.js.map))
  - `sources` field
    * [X] Must be present ([test](../blob/main/resources/sources-missing.js.map))
    * [X] Must be an array ([test](../blob/main/resources/sources-not-a-list-1.js.map))
    * [X] Array elements must be `null` or a string ([test](../blob/main/resources/sources-not-string-or-null.js.map))
  - `sourcesContent` field
    * [X] Optional, may be missing ([test](../blob/main/resources/sources-content-missing.js.map))
    * [X] Must be an array ([test](../blob/main/resources/sources-content-not-a-list-1.js.map))
    * [X] Array elements must be `null` or a string ([test](../blob/main/resources/sources-content-not-string-or-null.js.map))
  - `names` field
    * [X] Optional, may be missing ([test](../blob/main/resources/names-missing.js.map))
    * [X] Must be an array ([test](../blob/main/resources/names-not-a-list-1.js.map))
    * [X] Array elements must be strings ([test](../blob/main/resources/names-not-strings.js.map))
  - `mappings` field
    * [X] Must be present ([test](../blob/main/resources/mappings-missing.js.map))
    * [X] Must be a string ([test](../blob/main/resources/invalid-mapping-not-a-string-1.js.map))
    * [X] Empty string is valid ([test](../blob/main/resources/valid-mapping-empty-string.js))
  - `ignoreList` field: see below under "Ignore List"
  - [X] Extra unrecognized fields are allowed ([test](../blob/main/resources/unrecognized-property.js.map))
* Index maps
  - map with `sections` is treated as index map (covered by tests below)
  - `file` field
    * [X] Optional, allow missing ([test](../blob/main/resources/index-map-missing-file.js.map))
    * [X] Must be a string ([test](../blob/main/resources/index-map-file-wrong-type-1.js.map))
  - `sections` field
    * [X] Must be present (without `"sections"` it is a regular map, so it's indirectly tested)
    * [X] Must be an array ([test](../blob/main/resources/index-map-wrong-type-sections.js.map))
    * [X] An empty sections array is valid ([test](../blob/main/resources/index-map-empty-sections.js.map))
    * [X] Array elements are valid section objects
      - `offset` field
        * [X] Must be present ([test](../blob/main/resources/index-map-missing-offset.js.map))
        * `line` field
          - [X] Must be present ([test](../blob/main/resources/index-map-missing-offset-line.js.map))
          - [X] Must be a number ([test](../blob/main/resources/index-map-offset-line-wrong-type.js.map))
        * `column` field
          - [X] Must be present ([test](../blob/main/resources/index-map-missing-offset-column.js.map))
          - [X] Must be a number ([test](../blob/main/resources/index-map-offset-column-wrong-type.js.map))
      - `map` field
        * [X] Must be present ([test](../blob/main/resources/index-map-missing-map.js.map))
        * [X] Must be an object ([test](../blob/main/resources/index-map-wrong-type-map.js.map))
        * [X] Must be a valid source map ([test](../blob/main/resources/index-map-invalid-sub-map.js.map))
    - [X] Sections are in order (the spec is not 100% clear, but assumption is increasing numeric order, may need subtests) ([test](../blob/main/resources/index-map-invalid-order.js.map))
    - [X] Sections are non-overlapping (the definition of overlap is not clear, may need subtests) ([test](../blob/main/resources/index-map-invalid-overlap.js.map))
* Mappings format
  - [X] Each line is separated by ";", segments by "," ([test](../blob/main/resources/invalid-mapping-bad-separator.js.map))
  - [X] A line may consist of zero segments (e.g., ";;") ([test](../blob/main/resources/valid-mapping-empty-groups.js.map))
  - [X] Must have 1, 4, or 5 fields
     * [X] Must have greater than zero fields ([test](../blob/main/resources/invalid-mapping-segment-with-zero-fields.js.map))
     * [X] Cannot have 2 fields ([test](../blob/main/resources/invalid-mapping-segment-with-two-fields.js.map))
     * [X] Cannot have 3 fields ([test](../blob/main/resources/invalid-mapping-segment-with-three-fields.js.map))
  - [X] The source index must not be out of bounds of the sources array ([test](../blob/main/resources/invalid-mapping-segment-source-index-out-of-bounds.js.map))
  - [X] The name index must not be out of bounds of the names array ([test](../blob/main/resources/invalid-mapping-segment-name-index-out-of-bounds.js.map))
  - Absolute VLQ values must be non-negative
    * [X] The column must be non-negative ([test](../blob/main/resources/invalid-mapping-segment-negative-column.js.map))
    * [X] The source index must be non-negative ([test](../blob/main/resources/invalid-mapping-segment-negative-source-index.js.map))
    * [X] The original line must be non-negative ([test](../blob/main/resources/invalid-mapping-segment-negative-original-line.js.map))
    * [X] The original column must be non-negative ([test](../blob/main/resources/invalid-mapping-segment-negative-original-column.js.map))
    * [X] The name index must be non-negative ([test](../blob/main/resources/invalid-mapping-segment-negative-name-index.js.map))
  - Relative VLQ values must be non-negative after adding to previous value
    * [X] The column must be non-negative ([test](../blob/main/resources/invalid-mapping-segment-negative-relative-column.js.map))
    * [X] The source index must be non-negative ([test](../blob/main/resources/invalid-mapping-segment-negative-relative-source-index.js.map))
    * [X] The original line must be non-negative ([test](../blob/main/resources/invalid-mapping-segment-negative-relative-original-line.js.map))
    * [X] The original column must be non-negative ([test](../blob/main/resources/invalid-mapping-segment-negative-relative-original-column.js.map))
    * [X] The name index must be non-negative ([test](../blob/main/resources/invalid-mapping-segment-negative-relative-name-index.js.map))
* Ignore list
  - [X] An ignore list is optional, may be missing (many tests indirectly)
  - [X] An ignore list can't be a non-array value ([test](../blob/main/resources/ignore-list-wrong-type-3.js.map))
  - [X] An ignore list can be empty ([test](../blob/main/resources/ignore-list-empty.js.map))
  - [X] An ignore list entry must be a non-negative integer ([test](../blob/main/resources/ignore-list-wrong-type-1.js.map))
  - [X] An ignore list entry cannot be out-of-bounds of the sources array ([test](../blob/main/resources/ignore-list-out-of-bounds-1.js.map))
  - [X] Ignore list entries are detected and are present ([test](../blob/main/resources/ignore-list-valid-1.js.map))
  - [X] Items not specified in the ignore list don't show up as ignored
* Mappings semantics
  - [ ] A source map with no mappings does not map any position. (negative mapping tests not supported yet)
  - [X] A single field segment gets mapped to the correct line and column. ([test](../blob/main/resources/mapping-semantics-single-field-segment.js.map))
  - [X] A four field segment gets mapped to the correct line and column. ([test](../blob/main/resources/mapping-semantics-four-field-segment.js.map))
  - [X] A five field segment gets mapped to the correct line and column. ([test](../blob/main/resources/mapping-semantics-five-field-segment.js.map))
  - [X] When a name is present in a segment, it is correctly mapped. ([test](../blob/main/resources/basic-mapping.js.map))
  - [X] When a source is present in a segment, it is correctly mapped. ([test](../blob/main/resources/basic-mapping.js.map))
  - [X] The second occurrence of a field segment in a line is mapped relative to the previous one. ([test](../blob/main/resources/mapping-semantics-relative-1.js.map))
  - [X] When a new line starts, the generated column field resets to zero rather than being relative to the previous line. ([test](../blob/main/resources/mapping-semantics-column-reset.js.map))
  - [X] For fields other than the generated column, a segment field that has occurred once in a previous line is mapped relatively when it occurs in the next line. ([test](../blob/main/resources/mapping-semantics-relative-2.js.map))
  - [X] Ensure that a transitive source map mapping works as expected (see [issue 13](https://github.com/tc39/source-map-tests/issues/13))
  - Index maps are correctly used in mappings
    * [X] An index map with one sub-map will map correctly. ([test](../blob/main/resources/basic-mapping-as-index-map.js.map))
    * [X] An index map with multiple sub-maps will map correctly, with appropriate offsets for the second and later sub-maps. ([test](../blob/main/resources/index-map-two-concatenated-sources.js.map))
* Resolution of sources
  - [X] When `sourceRoot` is provided, it is prepended to any `sources` entries and will be mapped with the full URL. ([test](../blob/main/resources/source-root-resolution.js.map))
  - [ ] If the source URL is an absolute URL, it is resolved as an absolute URL. (it's hard to test this aspect of URL resolution in a platform independent way, currently not tested)
  - [ ] If the source URL is a relative URL, it is resolved relative to the source map path. (see above)
* Other formats
   - Wasm support
      * [ ] Test a generated source that is Wasm format (.wasm file with custom section).
   - CSS
      * [ ] Test a generated source that is a CSS file.

# Proposals

## Scopes proposal

* Format validation
   - `originalScopes`
      * [ ] `originalScopes` is optional (NB: check with spec text)
      * [ ] Must be an array
      * [ ] Array items must be strings (NB: or null?)
      * [ ] The length of `originalScopes` should be less than or equal to the length of `sources`
   - `generatedRanges`
      * [ ] `generatedRanges` is optional
      * [ ] Must be a string
* Decoding scopes
   - [ ] Scope strings are composed of VLQ fields, `;`, or `,`
   - [ ] Invalid base64 characters are rejected
   - Original scope items
   - Generated range items
      * [ ] Length of an item is 1 field or greater
* Scope semantics