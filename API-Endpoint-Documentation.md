Every endpoint on a standard instance is prefixed by `/api/v1`.

All requests are JSON, therefore they must all include a `Content-Type` header with a value of `application/json`.

### `GET /document/<id>`

#### Request Parameters

* `id (type: String)`
	* **Description**: ID associated with document.
	* **Required:** True
	* **Length:** Set in Config (Default: 12)

#### Response Body

```json
{
	"id": "...",
	"content": "...",
	"dateCreated": "..."
}
```

* `id (type: String)`
	* **Description:** ID associated with document.
	* **Length:** Set in Config (Default: 12 chars)
	* **Notes:** Will always be the same as the key parameter in request body.
* `content (type: String)`
	* **Description:** The content of the requested document.
	* **Max Length:** Set in Config (Default: 400,000 chars)
	* **Min Length:** 2 chars
	* **Notes:** New lines are encoded with a `\n`
* `dateCreated (type: String/Date)`
	* **Description:** The timestamp the document was created.

#### cURL

```bash
curl --request GET \
  --url http://localhost:7777/api/v1/document/<id>
```

### `POST /document`

#### Request Body

```json
{
	"content": "..."
}
```

* `content (type: String)`
	* **Description:** The content of the requested document.
	* **Max Length:** Set in Config (Default: 400,000 chars)
	* **Min Length:** 2 chars

#### Response Body

```json
{
	"id": "...",
	"content": "..."
}
```

* `id (type: String)`
	* **Description:** Key/id associated with document.
	* **Length:** Set in Config (Default: 12 chars)
* `content (type: String)`
	* **Description:** The content of the requested document.
	* **Max Length:** Set in Config (Default: 400,000 chars)
	* **Min Length:** 2 chars
	* **Notes:** New lines are encoded with a `\n`. Will always be the same as the key parameter in request body.

#### cURL

```bash
curl --request POST \
  --url http://localhost:7777/api/v1/document \
  --header 'content-type: application/json' \
  --data '{
	"content": "..."
  }'
```