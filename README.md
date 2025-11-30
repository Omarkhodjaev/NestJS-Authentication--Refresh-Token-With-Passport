# NestJS Authentication - O'rnatish va Ishga Tushirish

## 1. Kerakli paketlarni o'rnatish

```bash
npm install --save @nestjs/typeorm typeorm pg
npm install --save @nestjs/passport passport passport-local passport-jwt
npm install --save @nestjs/jwt @nestjs/config
npm install --save bcrypt
npm install --save class-validator class-transformer
npm install --save-dev @types/passport-local @types/passport-jwt @types/bcrypt
```


## 6. API Endpointlar

### Ro'yxatdan o'tish
```bash
POST http://localhost:3000/auth/register
Content-Type: application/json

{
  "email": "user@example.com",
  "password": "password123",
  "firstName": "John",
  "lastName": "Doe"
}
```

### Login
```bash
POST http://localhost:3000/auth/login
Content-Type: application/json

{
  "email": "user@example.com",
  "password": "password123"
}
```

**Response:**
```json
{
  "accessToken": "eyJhbGciOiJIUzI1NiIsInR5cCI6IkpXVCJ9...",
  "refreshToken": "eyJhbGciOiJIUzI1NiIsInR5cCI6IkpXVCJ9..."
}
```

### Token Yangilash
```bash
POST http://localhost:3000/auth/refresh
Authorization: Bearer {refreshToken}
```

### Profil olish (himoyalangan)
```bash
GET http://localhost:3000/auth/profile
Authorization: Bearer {accessToken}
```

### Logout
```bash
POST http://localhost:3000/auth/logout
Authorization: Bearer {accessToken}
```


```

