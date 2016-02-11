# Contents
- Proposed directory structure
- [Test file format](#test_file_format)
  - [meta](#meta)
  - [request](#request)
  - [response](#response)

# Proposed directory structure

# Test file format
A JSON object **MUST** be at the root of every testparser test. This object defines a test's "top level".
A test **MUST** contain the following top-level members:
- `request`, object
- `response`, object

A test **MAY** contain any of these top-level members:
- `meta`, object

For example:
```json
{
  "meta": {
  },
  "request": {
    "url": "article"
  },
  "response": {
    "statusCode": 200
  }
}
```

## meta
The top-level `meta` object MAY contain any of the following members:
- `order`, integer defaults is `0`
- `description`, string
- `ignore`, boolean defaults is `false`
- `JSONbody`, boolean defaults is `true`

## request
The top-level `request` object **MUST** contain  following members:
- `url`, string.

The top-level `request` object MAY contain any of the following members:
- `method`, string default is `"GET"`
- `headers`, array
- `body`, string|object|array of strings and objects
- `iterators`, object

## response
The top-level `response` object **MUST** contain the following members:
- `statusCode`, integer|integer[]

The top-level `response` object MAY contain any of the following members:
- `headers`, object
- `ruleObjects`, object[]
- `export`, object
