# Contents
- [Proposed directory structure](#proposed-directory-structure)
- [Test file format](#test-file-format)
 - [meta](#meta)
 - [request](#request)
 - [response](#response)

# Proposed directory structure
The tests directory is proposed, based on [this](https://github.com/phramework/testphase/issues/18#issuecomment-182860257) example: 
- The directory /tests contains:
 - /base, for base API
 - /administrator, for admin API

- In /base can use only GET method to the following endpoints:
 - GET /article, /article/{id}, /article/{id}/relationships/tag, /article/{id}/relationships/author
 - GET /tag, /tag/{id}, 
 - GET /user, /user/{id}
  - Example, we want to (test if there is)/(GET) an article with id=2. We would then test at the /article/{2} endpoint.
  - In another example, we want to (GET) the author of the article with id=2. We would then test at the /article/{2}/relationships/author endpoint.

- In /administrator, methods GET, POST, PATCH and DELETE can be applied to 
 - /article: GET,POST
 - /article/{id}: GET,PATCH,DELETE
 - /tag: GET,POST
 - /tag/{id}: GET,PATCH,DELETE
  - Example, we want to test the administrator's accessibility to add content to an article with id=2. We would then test the PATCH verb at the /administrator/article/{2} endpoint.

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
The top-level `meta` object **MAY** contain any of the following members:
- `order`, integer defaults is `0`
- `description`, string
- `ignore`, boolean defaults is `false`
- `JSONbody`, boolean defaults is `true`

## request
The top-level `request` object **MUST** contain following members:
- `url`, string.

The top-level `request` object **MAY** contain any of the following members:
- `method`, string default is `"GET"`
- `headers`, array
- `body`, string|object|array of strings and objects
- `iterators`, object

## response
The top-level `response` object **MUST** contain the following members:
- `statusCode`, integer|integer[]

The top-level `response` object **MAY** contain any of the following members:
- `headers`, object
- `ruleObjects`, object[]
- `export`, object

### statusCode
`statusCode` can be an integer or an array with integer elements.
`statusCode` is used to validate response's HTTP response code. See [*HTTP/1.1* Response Status Codes](https://tools.ietf.org/html/rfc7231#section-6)


For example
```json
{
  "request": {
    "url": "article"
  },
  "response": {
    "statusCode": 200
  }
}
```
```json
{
  "request": {
    "url": "article"
  },
  "response": {
    "statusCode": [200, 201, 204]
  }
}
```

### headers
Members of `headers` object are pairs of name, value where name is a HTTP header request field and value is the value of that header.

`headers` are used as a rule to validate the HTTP response's headers. See [*HTTP/1.1* Response Header Fields](https://tools.ietf.org/html/rfc7231#section-7)

For example
```json
{
  "request": {
    "url": "article"
  },
  "response": {
    "statusCode": 200,
    "headers": {
      "Accept": "application/json",
      "Content-Type": "application/json",
    }
  }
}
```