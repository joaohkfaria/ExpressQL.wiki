# 1. Creating a User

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

Example of return:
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

# 2. Getting all users

## Example

The example below, will get id and name from all users:
```graphql
{
  users {
    id,
    name
  }
}
```

Example of return:
```
{
  "data": {
    "users": [
      {
        "id": "59b03e568ce6e41d50459410",
        "name": "Kersul"
      },
      {
        "id": "59b03f158ce6e41d50459411",
        "name": "John"
      },
      {
        "id": "59b03f198ce6e41d50459412",
        "name": "Rich"
      }
    ]
  }
}
```

# 3. Deleting a user

## Example

The example below, will delete user from the given id:
```graphql
mutation {
  deleteUser(id: "59b03f198ce6e41d50459412") {
    id
  }
}
```

Example of return:
```json
{
  "data": {
    "deleteUser": {
      "id": "59b03f198ce6e41d50459412"
    }
  }
}
```

# 4. Authenticating a User

## Example

The example below we are getting a token for a user:
```graphql
mutation {
  authUser(auth: {
    email: "kersul@kersul.com",
    password: "1234"
  }){
    token
  }
}
```

Example of return:
```json
{
  "data": {
    "authUser": {
      "token": "eyJhbGciOiJIUzI1NiIsInR5cCI6IkpXVCJ9.eyJpZCI6IjU5YjAzZTU2OGNlNmU0MWQ1MDQ1OTQxMCIsImVtYWlsIjoia2Vyc3VsQGtlcnN1bC5jb20iLCJjcmVhdGVkQXQiOiIyMDE3LTA5LTA2VDIwOjIwOjE4LjYyN1oiLCJpYXQiOjE1MDQ3MjkyMTh9.X_95Rswd56hXKQiCx0rVpL1qCso45QX_WibSUsXz68s"
    }
  }
}
```
