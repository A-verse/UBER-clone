# 🚀 Backend API Documentation (Production Ready)

---

# 👤 Users Module

---

## 🔹 1. Register User

### `POST /users/register`

### Description

Creates a new user account.

### Request Body (JSON)

```json
{
  "fullname": {
    "firstname": "John",
    "lastname": "Doe"
  },
  "email": "john@example.com",
  "password": "123456"
}
```

### Validation Rules

| Field     | Type   | Required | Rules            |
| --------- | ------ | -------- | ---------------- |
| firstname | string | ✅        | min 3 characters |
| lastname  | string | ❌        | min 3 characters |
| email     | string | ✅        | valid email      |
| password  | string | ✅        | min 6 characters |

---

### ✅ Success Response (201 Created)

```json
{
  "user": {
    "_id": "user_id",
    "fullname": {
      "firstname": "John",
      "lastname": "Doe"
    },
    "email": "john@example.com"
  },
  "token": "JWT_TOKEN"
}
```

⚠️ **Important:**
Password should NEVER be returned in response.

---

---

## 🔹 2. Login User

### `POST /users/login`

### Request Body

```json
{
  "email": "john@example.com",
  "password": "123456"
}
```

### ✅ Success Response (200 OK)

```json
{
  "user": {
    "_id": "user_id",
    "fullname": {
      "firstname": "John",
      "lastname": "Doe"
    },
    "email": "john@example.com"
  },
  "token": "JWT_TOKEN"
}
```

---

## 🔹 3. Get User Profile

### `GET /users/profile`

### Authentication

```
Authorization: Bearer <token>
```

### ✅ Success Response

```json
{
  "user": {
    "_id": "user_id",
    "fullname": {
      "firstname": "John",
      "lastname": "Doe"
    },
    "email": "john@example.com"
  }
}
```

---

## 🔹 4. Logout User

### `GET /users/logout`

### Authentication

Bearer token required.

### ✅ Success Response

```json
{
  "message": "Logout successful"
}
```

---

# 🚗 Captains Module

---

## 🔹 1. Register Captain

### `POST /captains/register`

### Request Body

```json
{
  "fullname": {
    "firstname": "Alex",
    "lastname": "Smith"
  },
  "email": "alex@example.com",
  "password": "123456",
  "vehicle": {
    "color": "White",
    "plate": "AB1234",
    "capacity": 4,
    "vehicleType": "car"
  }
}
```

### Validation

| Field       | Rules                                  |
| ----------- | -------------------------------------- |
| vehicleType | must be `car`, `motorcycle`, or `auto` |
| capacity    | minimum 1                              |

---

### ✅ Success Response

```json
{
  "captain": {
    "_id": "captain_id",
    "fullname": {
      "firstname": "Alex",
      "lastname": "Smith"
    },
    "email": "alex@example.com",
    "vehicle": {
      "color": "White",
      "plate": "AB1234",
      "capacity": 4,
      "vehicleType": "car"
    }
  },
  "token": "JWT_TOKEN"
}
```

---

## 🔹 2. Login Captain

### `POST /captains/login`

```json
{
  "email": "alex@example.com",
  "password": "123456"
}
```

### ✅ Success Response

(Same structure as register response)

---

## 🔹 3. Captain Profile

### `GET /captains/profile`

Requires Bearer token.

---

## 🔹 4. Logout Captain

### `GET /captains/logout`

```json
{
  "message": "Logout successful"
}
```

---

# 🗺 Maps Module

---

## 🔹 1. Get Coordinates

### `GET /maps/get-coordinates`

```
/maps/get-coordinates?address=1600+Amphitheatre+Parkway
```

### ✅ Response

```json
{
  "lat": 37.4224764,
  "lng": -122.0842499
}
```

---

## 🔹 2. Get Distance & Duration

### `GET /maps/get-distance-time`

```
/maps/get-distance-time?origin=A&destination=B
```

### Response

```json
{
  "distance": {
    "text": "2,789 miles",
    "value": 4486540
  },
  "duration": {
    "text": "1 day 18 hours",
    "value": 154800
  }
}
```

---

## 🔹 3. Get Location Suggestions

### `GET /maps/get-suggestions`

```
/maps/get-suggestions?input=New York
```

### Response

```json
[
  "New York, NY, USA",
  "New York City Hall, NY, USA"
]
```

---

# 🚕 Rides Module

---

## 🔹 1. Create Ride

### `POST /rides/create`

### Authentication Required

```json
{
  "pickup": "Location A",
  "destination": "Location B",
  "vehicleType": "car"
}
```

### ✅ Response

```json
{
  "ride": {
    "_id": "ride_id",
    "user": "user_id",
    "pickup": "Location A",
    "destination": "Location B",
    "fare": 120,
    "status": "pending",
    "duration": 900,
    "distance": 5000,
    "otp": "4532"
  }
}
```

---

## 🔹 2. Get Fare Estimate

### `GET /rides/get-fare`

```
/rides/get-fare?pickup=A&destination=B
```

### Response

```json
{
  "auto": 50,
  "car": 75,
  "moto": 40
}
```

