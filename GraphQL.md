# Creating a User

## Example
This example will create a user and returns the fields id and password.

```graphql
mutation {
  createUser(user: {
    name: "Kersul",
    email: "kersul@kersul.com",
    password: "1234",
    birthday: "1990-02-01T10:00:00.000Z"
  }) {
    id,
    password,
  }
}
```

Will return:
```json
{
  "data": {
    "createUser": {
      "id": "59b03e568ce6e41d50459410",
      "password": "$2a$10$mmUyPGv1DJtgLpwG7DULu.tgz0srAxOtrUd3b.fEul9WhG1qTrcce"
    }
  }
}
```
