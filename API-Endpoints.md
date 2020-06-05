Every endpoint on a standard instance is prefixed by `/api/v1`.

### `GET /documents`

#### Body

```json
{
	"key": "..."
}
```

* `key (type: String)`
	* **Required:** True
	* **Max Length:** Set in Config (Default: 12)
	* **Min Length:** Set in Config (Default: 12)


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