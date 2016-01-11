```json
{
    "type": "object",
    "minProperties": 0,
    "required": [
        "request",
        "response"
    ],
    "properties": {
        "meta": {
            "type": "object",
            "minProperties": 0,
            "required": [],
            "properties": {
                "order": {
                    "type": "integer",
                    "minimum": -99999999,
                    "maximum": 99999999,
                    "multipleOf": 1,
                    "default": 0
                },
                "ignore": {
                    "type": "boolean",
                    "default": false
                },
                "description": {
                    "type": "string",
                    "minLength": 0,
                    "raw": false
                },
                "JSONbody": {
                    "type": "boolean",
                    "default": true
                }
            }
        },
        "request": {
            "type": "object",
            "minProperties": 0,
            "required": [
                "url"
            ],
            "properties": {
                "url": {
                    "type": "string",
                    "minLength": 1,
                    "maxLength": 2048,
                    "raw": false
                },
                "method": {
                    "type": "string",
                    "minLength": 0,
                    "raw": false,
                    "default": "GET"
                },
                "headers": {
                    "type": "array",
                    "minItems": 0,
                    "uniqueItems": false,
                    "default": []
                },
                "body": {
                    "type": "object",
                    "minProperties": 0,
                    "required": [],
                    "properties": [],
                    "default": {}
                }
            }
        },
        "response": {
            "type": "object",
            "minProperties": 0,
            "required": [
                "statusCode"
            ],
            "properties": {
                "statusCode": {
                    "anyOf": [
                        {
                            "type": "unsignedinteger",
                            "minimum": 100,
                            "maximum": 999,
                            "multipleOf": 1
                        },
                        {
                            "type": "array",
                            "minItems": 1,
                            "maxItems": 10,
                            "items": {
                                "default": null
                            },
                            "uniqueItems": false
                        }
                    ]
                },
                "headers": {
                    "type": "object",
                    "minProperties": 0,
                    "required": [],
                    "properties": [],
                    "default": {}
                },
                "ruleObjects": {
                    "type": "array",
                    "minItems": 0,
                    "uniqueItems": false,
                    "default": []
                },
                "export": {
                    "type": "object",
                    "minProperties": 0,
                    "required": [],
                    "properties": [],
                    "default": {}
                }
            }
        }
    }
}
```