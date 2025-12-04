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
        validateScore.js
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
npm run seed
npm run dev
```

------------------------------------------------------------------------


## 📌 Rotas Principais

## 🔐 Auth

### **POST `/auth/sign-up`**
<details>
<summary>Exemplo de Body</summary>

```json
{
  "name": "User",
  "email": "user@example.com",
  "password": "123456",
  "role": "user"
}
```
</details>

### **POST `/auth/sign-in`**
<details>
<summary>Exemplo de Body</summary>

```json
{
  "email": "user@example.com",
  "password": "123456"
}
```
</details>

---

## 📍 Places

### **GET `/places`**

### **GET `/places/:id`**

### **POST `/places`**
<details>
<summary>Exemplo de Body</summary>

```json
{
  "name": "Parque Nacional",
  "description": "Área verde com trilhas",
  "location": "Rio de Janeiro"
}
```
</details>

### **PUT `/places/:id`**
<details>
<summary>Exemplo de Body</summary>

```json
{
  "name": "Parque Nacional Atualizado",
  "description": "Trilhas + área para piquenique",
  "location": "RJ - Brasil"
}
```
</details>

### **DELETE `/places/:id`**

---

## 💬 Comments

### **GET `/comments/:placeId`**

### **POST `/comments`**
<details>
<summary>Exemplo de Body</summary>

```json
{
  "content": "Lugar incrível!",
  "placeId": "place_id_aqui"
}
```
</details>

### **DELETE `/comments/:id`**

---

## ⭐ Ratings

### **POST `/ratings`**
<details>
<summary>Exemplo de Body</summary>

```json
{
  "score": 5,
  "placeId": "place_id_aqui"
}
```
</details>

### **GET `/ratings/:placeId`**

---

## 📅 Availability

### **POST `/availability`**
<details>
<summary>Exemplo de Body</summary>

```json
{
  "placeId": "place_id_aqui",
  "date": "2025-01-20T09:00:00.000Z",
  "isOpen": true,
  "notes": "Aberto somente pela manhã"
}
```
</details>

### **GET `/availability/:placeId`**

### **PUT `/availability/:availabityId`**
<details>
<summary>Exemplo de Body</summary>

```json
{
  "placeId": "place_id_aqui",
  "date": "2025-01-20T09:00:00.000Z",
  "isOpen": true,
  "notes": "Aberto somente pela tarde"
}
```
</details>

### **DELETE `/availability/:availabityId`**

------------------------------------------------------------------------

## 👥 Participantes do Projeto
- LUIDI DE SOUZA PIRES 
- Gustavo Moreira Dantas
- Roberta Mendes da Silva