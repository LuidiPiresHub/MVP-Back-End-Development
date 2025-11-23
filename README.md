# MVP Explorer --- API

API para gerenciar atrações turísticas, incluindo cadastro de lugares,
avaliações, comentários, disponibilidade e autenticação.

------------------------------------------------------------------------

## 🚀 Tecnologias

-   **Node.js**
-   **Express**
-   **Prisma ORM**
-   **JWT**
-   **Zod**
-   **SQLite**

------------------------------------------------------------------------

## 📁 Estrutura do Projeto

    src/
      modules/
        auth/
          auth.controller.js
          auth.service.js
          auth.routes.js
        places/
          places.controller.js
          places.service.js
          places.routes.js
        comments/
          comments.controller.js
          comments.service.js
          comments.routes.js
        ratings/
          ratings.controller.js
          ratings.service.js
          ratings.routes.js
        availability/
          availability.controller.js
          availability.service.js
          availability.routes.js

      routes/
        index.js

      schemas/
        auth.js

      middlewares/
        isAdmin.js
        validateSchema.js
        validateToken.js

      database/
        prisma.js

      config/
        token.js

      utils/
        jwtFunctions.js

      server.js
      app.js

    prisma/
      schema.prisma

------------------------------------------------------------------------

## 🔐 Autenticação

-   Registro e login.
-   Tokens JWT.
-   Middleware `validateToken`.
-   Middleware `isAdmin`.

------------------------------------------------------------------------

## 📍 Places (Atrações)

-   CRUD completo.
-   Ligação com comentários, notas e disponibilidade.

------------------------------------------------------------------------

## ⭐ Ratings

-   Cada usuário pode avaliar um lugar uma vez.
-   Atualiza a média automaticamente.

------------------------------------------------------------------------

## 💬 Comments

-   CRUD simples.
-   Relacionado ao usuário e ao lugar.

------------------------------------------------------------------------

## 🕒 Availability

-   Registra horários de funcionamento da atração.
-   Pode ser usado para exibir horários futuros no frontend.

------------------------------------------------------------------------

## 🗄 Database (Prisma)

-   Arquivo `schema.prisma` com todos os models.

------------------------------------------------------------------------

## ▶️ Rodando o Projeto

Renomie o arquivo `.env.example` para `.env` e depois execute no terminal:

``` bash
npm install
npx prisma migrate dev --name init
npm run dev
```

------------------------------------------------------------------------

## 📌 Rotas Principais

### Auth

-   POST `/auth/sign-up`
-   POST `/auth/sign-in`

### Places

-   GET `/places`
-   POST `/places`
-   PATCH `/places/:id`
-   DELETE `/places/:id`

### Comments

-   GET `/comments/place/:placeId`
-   POST `/comments`
-   DELETE `/comments/:id`

### Ratings

-   POST `/ratings`
-   GET `/ratings/place/:placeId`

### Availability

-   POST `/availability`
-   GET `/availability/place/:placeId`

------------------------------------------------------------------------