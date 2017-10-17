# Welcome to the alto-orchestrator wiki!

### Orchestrator API

* Register to orchestrator: `/route`

    ``` json
    {
        "TBD": "TBD"
    }
    ```

* Provide a task to schedule: `/task`

    ```json
    {
      "$schema": "http://json-schema.org/draft-06/schema#",
      "title": "Task",
      "description": "A task to be scheduled",
      "type": "object",
      "properties": {
        "id": {
          "description": "The id of the task",
          "type": "integer"
        },
        "transferes": {
          "description": "The transferes of the task",
          "type": "array",
          "uniqueItems": true,
          "minItems": 0,
          "items": {
            "type": "object",
            "properties": {
              "src_ip": {
                  "type": "string",
                  "pattern": "^((([0-9]|[1-9][0-9]|1[0-9]{2}|2[0-4][0-9]|25[0-5])\\.){3}([0-9]|[1-9][0-9]|1[0-9]{2}|2[0-4][0-9]|25[0-5]))|$"
              },
              "dst_ip": {
                  "type": "string",
                  "pattern": "^((([0-9]|[1-9][0-9]|1[0-9]{2}|2[0-4][0-9]|25[0-5])\\.){3}([0-9]|[1-9][0-9]|1[0-9]{2}|2[0-4][0-9]|25[0-5]))|$"
              },
              "src_port": {
                  "type": "integer",
                  "minimum": 0,
                  "maximum": 65535
              },
              "dst_port": {
                  "type": "integer",
                  "minimum": 0,
                  "maximum": 65535
              },
              "protocol": {
                  "type": "string",
                  "enum": ["tcp", "udp", "sctp"]
              },
              "filesize": {
                  "type": "integer",
                  "minimum": 0
              }
            },
            "required": ["src_ip", "dst_ip", "src_port", "dst_port", "protocol"]
          }
        }
      },
      "required": ["id", "transferes"]
    }
    ```
