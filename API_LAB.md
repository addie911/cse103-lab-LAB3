# CSE103 Lab — API and JSON Analysis

## Tools

| Tool | Version |
|---|---|
| curl | 8.22.0 |
| jq | 1.8.2 |
| Python | 3.14.6 |

## Endpoint observations

| Request | Status | Content-Type | Result |
|---|---:|---|---|
| `GET /posts/1` | 200 | `application/json; charset=utf-8` | Keys: `body`, `id`, `title`, `userId` |
| `GET /posts` | 200 | `application/json; charset=utf-8` | 100 posts |
| `GET /users/1` | 200 | `application/json; charset=utf-8` | Leanne Graham, `Sincere@april.biz`, Gwenborough |
| `GET /comments?postId=1` | 200 | `application/json; charset=utf-8` | 5 comments |
| `GET /users` | 200 | `application/json; charset=utf-8` | 10 users; saved to `users.json` |
| `GET /posts?userId=1` | 200 | `application/json; charset=utf-8` | 10 posts |

## First request

Raw JSON from `https://jsonplaceholder.typicode.com/posts/1`:

```json
{
  "userId": 1,
  "id": 1,
  "title": "sunt aut facere repellat provident occaecati excepturi optio reprehenderit",
  "body": "quia et suscipit\nsuscipit recusandae consequuntur expedita et cum\nreprehenderit molestiae ut ut quas totam\nnostrum rerum est autem sunt rem eveniet architecto"
}
```

Field names (keys): `userId`, `id`, `title`, `body`.

## User extraction

```bash
curl -sS https://jsonplaceholder.typicode.com/users/1 | jq '.name, .email'
```

Output:

```text
"Leanne Graham"
"Sincere@april.biz"
```

## Postman observations

The equivalent Postman request was checked with `curl`:

- `GET https://jsonplaceholder.typicode.com/users` → **200 OK**, `Content-Type: application/json`.
- `GET https://jsonplaceholder.typicode.com/posts?userId=1` → **200 OK**, returned **10 posts**.
- The query parameter is `userId=1`.
- JSON data types observed: strings for names/emails/titles, numbers for IDs, arrays for collections, and nested objects for fields such as `address`.

## Saved output and analysis

`users.json` was saved with:

```bash
curl -sS https://jsonplaceholder.typicode.com/users > users.json
```

Useful `jq` queries:

```bash
jq 'length' users.json
jq '.[].name' users.json
jq '.[] | {name: .name, city: .address.city}' users.json
jq --arg city Gwenborough '[.[] | select(.address.city==$city)] | length' users.json
```

Results:

- 10 users saved.
- Users in **Gwenborough**: **1**.
- GitHub profile (`addie911`) returned: name **Addie**, public repositories **3**, followers **0**.
