{
  "openapi": "3.0.1",
  "info": {
    "title": "OpenAPI definition",
    "version": "v0"
  },
  "servers": [
    {
      "url": "http://localhost:8080",
      "description": "Generated server url"
    }
  ],
  "paths": {
    "/rules_api/add": {
      "post": {
        "tags": [
          "rule-api-controller"
        ],
        "operationId": "addRule",
        "requestBody": {
          "content": {
            "application/json": {
              "schema": {
                "$ref": "#/components/schemas/Rule"
              }
            }
          },
          "required": true
        },
        "responses": {
          "200": {
            "description": "OK",
            "content": {
              "*/*": {
                "schema": {
                  "$ref": "#/components/schemas/Rule"
                }
              }
            }
          }
        }
      }
    },
    "/management/clear-caches": {
      "post": {
        "tags": [
          "management-controller"
        ],
        "operationId": "clearCashes",
        "responses": {
          "200": {
            "description": "OK"
          }
        }
      }
    },
    "/rules_api/stats": {
      "get": {
        "tags": [
          "rule-api-controller"
        ],
        "operationId": "getStats",
        "responses": {
          "200": {
            "description": "OK",
            "content": {
              "*/*": {
                "schema": {
                  "type": "array",
                  "items": {
                    "$ref": "#/components/schemas/Statistics"
                  }
                }
              }
            }
          }
        }
      }
    },
    "/rules_api/getAll": {
      "get": {
        "tags": [
          "rule-api-controller"
        ],
        "operationId": "getAllRules",
        "responses": {
          "200": {
            "description": "OK",
            "content": {
              "*/*": {
                "schema": {
                  "type": "array",
                  "items": {
                    "$ref": "#/components/schemas/RuleDTO"
                  }
                }
              }
            }
          }
        }
      }
    },
    "/rules_api/getAllRulesById/{userId}": {
      "get": {
        "tags": [
          "rule-api-controller"
        ],
        "operationId": "getAllRulesByUserId",
        "parameters": [
          {
            "name": "userId",
            "in": "path",
            "required": true,
            "schema": {
              "type": "string",
              "format": "uuid"
            }
          }
        ],
        "responses": {
          "200": {
            "description": "OK",
            "content": {
              "*/*": {
                "schema": {
                  "type": "array",
                  "items": {
                    "$ref": "#/components/schemas/DynamicRule"
                  }
                }
              }
            }
          }
        }
      }
    },
    "/recommendation/{userId}": {
      "get": {
        "tags": [
          "recommendations-controller"
        ],
        "operationId": "getRecommendations",
        "parameters": [
          {
            "name": "userId",
            "in": "path",
            "required": true,
            "schema": {
              "type": "string",
              "format": "uuid"
            }
          }
        ],
        "responses": {
          "200": {
            "description": "OK",
            "content": {
              "*/*": {
                "schema": {
                  "type": "array",
                  "items": {
                    "$ref": "#/components/schemas/RecommendationDTO"
                  }
                }
              }
            }
          }
        }
      }
    },
    "/management/info": {
      "get": {
        "tags": [
          "management-controller"
        ],
        "operationId": "getServiceInfo",
        "responses": {
          "200": {
            "description": "OK",
            "content": {
              "*/*": {
                "schema": {
                  "type": "string"
                }
              }
            }
          }
        }
      }
    },
    "/rules_api/delete/{id}": {
      "delete": {
        "tags": [
          "rule-api-controller"
        ],
        "operationId": "deleteRule",
        "parameters": [
          {
            "name": "id",
            "in": "path",
            "required": true,
            "schema": {
              "type": "integer",
              "format": "int64"
            }
          }
        ],
        "responses": {
          "200": {
            "description": "OK",
            "content": {
              "*/*": {
                "schema": {
                  "type": "string"
                }
              }
            }
          }
        }
      }
    }
  },
  "components": {
    "schemas": {
      "DynamicRule": {
        "type": "object",
        "properties": {
          "query": {
            "type": "string"
          },
          "arguments": {
            "type": "array",
            "items": {
              "type": "string"
            }
          },
          "negate": {
            "type": "boolean"
          }
        }
      },
      "Rule": {
        "type": "object",
        "properties": {
          "id": {
            "type": "integer",
            "format": "int64"
          },
          "productName": {
            "type": "string"
          },
          "productId": {
            "type": "string",
            "format": "uuid"
          },
          "productText": {
            "type": "string"
          },
          "rule": {
            "type": "array",
            "items": {
              "$ref": "#/components/schemas/DynamicRule"
            }
          }
        }
      },
      "Statistics": {
        "type": "object",
        "properties": {
          "id": {
            "type": "integer",
            "format": "int64"
          },
          "rule": {
            "$ref": "#/components/schemas/Rule"
          },
          "count": {
            "type": "integer",
            "format": "int64"
          }
        }
      },
      "RuleDTO": {
        "type": "object",
        "properties": {
          "product_name": {
            "type": "string"
          },
          "product_id": {
            "type": "string",
            "format": "uuid"
          },
          "product_text": {
            "type": "string"
          },
          "rule": {
            "type": "array",
            "items": {
              "$ref": "#/components/schemas/DynamicRule"
            }
          }
        }
      },
      "RecommendationDTO": {
        "type": "object",
        "properties": {
          "id": {
            "type": "string",
            "format": "uuid"
          },
          "name": {
            "type": "string"
          },
          "text": {
            "type": "string"
          }
        }
      }
    }
  }
}