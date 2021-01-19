# API Definition

## Label Types

### `GET /labeltypes`

Get a list of the names of all label types.

**Parameters**

None

**Request body**

N/A

**Response body**

An array of strings. Each element in the string represents the name of a label type

**Return codes**
* `200`: success
* `500`: unexpected internal error