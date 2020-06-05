Every endpoint on a standard instance is prefixed by `/api/v1`.

### `GET /documents`

#### Request Body

```json
{
	"key": "..."
}
```

* `key (type: String)`
	* **Description**: Key/id associated with document.
	* **Required:** True
	* **Length:** Set in Config (Default: 12)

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
	* **Notes:** Will always be the same as the key parameter in request body.
* `content (type: String)`
	* **Description:** The content of the requested document.
	* **Max Length:** Set in Config (Default: 400,000 chars)
	* **Min Length:** 2 char(s)
	* **Notes:** New lines are encoded with a `\n`

#### cURL

```bash
curl --request GET \
  --url http://localhost:7777/api/v1/document \
  --header 'content-type: application/json' \
  --data '{
	"key": "..."
  }'
```

### `POST /documents`