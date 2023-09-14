# Welcome to the La-Guidonette wiki!

Access to the [Application](https://la-guidonette-cb96acbcabba.herokuapp.com/)
# Initialization

## Git
_After cloning the repo don’t forget to launch `git-init.sh` script in order to have the local git configuration of this project_

```bash
git switch develop && bash build/git-init.sh
```

## Environment
_Before running the application, you will need to set your environment_

### Node
First, you will need [node](https://nodejs.org/en). You will install it using [nvm](https://github.com/nvm-sh/nvm). Then you will be able to change the version of node you’re using:
```bash
nvm install v18.17.1
npm install -g npm@10.0.0
npm install -g angular/cli@14.2.1
```

### Java
It is necessary to have a minimum version of **jdk 18.X.X**
You can check using `java --version`

# API
| Call          | Type     | URL                         | Body                             | Return      |
|---------------|----------|-----------------------------|----------------------------------|-------------|
| `getProducts` | **GET**  | `/products?page=_&size=_`   |                                  | `[Product]` |
| `getProduct`  | **GET**  | `/products/<id>`            |                                  | `Product`   |
| `search`      | **GET**  | `/search?label_&category=_` |                                  | `[Product]` |
| `getUser`     | **GET**  | `/user/id`                  | *Header*: Token                    | `User`      |
| `payOrder`    | **POST** | `/payment`                  | *Header*: Order + Card and *Body*: Token | `Boolean`   |
| `createOrder` | **POST** | `/torders`                  | *Header*: Token                  | `Order`    |

# Liquibase

Everytime you change branch, you may need to _reset_ liquibase with
```
./mvnw liquibase:clearCheckSums liquibase:dropAll
```