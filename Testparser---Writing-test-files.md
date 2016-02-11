# Contents
- Proposed directory structure
- [Test file](#file_format)
  - [meta](#meta)
  - [request](#request)
  - [response](#response)

# Proposed directory structure

# File format
A JSON object **MUST** be at the root of every testparser test. This object defines a test's "top level".
A test **MUST** contain `request` top-level member.
A test **MAY** contain any of these top-level members:
- `meta`
- `response`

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
- `order`, integer
- `description`, string
- `ignore`, boolean

## request
The top-level `request` object **MUST** contain  following members:
- `url`, string.

The top-level `request` object MAY contain any of the following members:
- `method`, string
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
