# Welcome to the La-Guidonette wiki!


# Routes
| Call          | Type     | URL                         | Body                             | Return      |
|---------------|----------|-----------------------------|----------------------------------|-------------|
| `getProducts` | **GET**  | `/products?page=_&size=_`   |                                  | `[Product]` |
| `getProduct`  | **GET**  | `/products/<id>`            |                                  | `Product`   |
| `search`      | **GET**  | `/search?label_&category=_` |                                  | `[Product]` |
| `getUser`     | **GET**  | `/user/id`                  | *Header*: Token                    | `User`      |
| `payOrder`    | **POST** | `/payment`                  | *Header*: Order + Card and *Body*: Token | `Boolean`   |