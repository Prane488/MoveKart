# MoveKart V1 — Backend API

India's logistics platform — Auth + Booking + Matching + Payments monolith.

---

## What's built

| Module | Endpoints | Description |
|---|---|---|
| **Auth** | `/api/auth/**` | Phone OTP register & login → JWT token |
| **Vehicles** | `/api/vehicles/**` | Driver registers truck, updates GPS location |
| **Bookings** | `/api/bookings/**` | Create booking, smart matching, trip lifecycle |
| **Payments** | `/api/payments/**` | Razorpay order → webhook → escrow → payout |

---

## Prerequisites

- Java 17+ (Adoptium / Amazon Corretto)
- Maven 3.9+
- Docker Desktop (for Postgres + Redis)
- IntelliJ IDEA (Community is free)
- Postman (for testing)

---

## Step-by-step setup

### 1. Start the database and Redis

```bash
cd movekart
docker-compose up -d
```

Verify both are running:
```bash
docker ps
# Should show: movekart-postgres, movekart-redis
```

### 2. Configure secrets

Open `src/main/resources/application.properties` and set:

```properties
# Generate a strong Base64 key:
#   openssl rand -base64 32
app.jwt.secret=REPLACE_WITH_YOUR_GENERATED_KEY

# Get from razorpay.com/dashboard → Settings → API Keys → Test Keys
app.razorpay.key-id=rzp_test_XXXX
app.razorpay.key-secret=XXXX

# Set to true for local dev — OTP prints to console instead of sending SMS
app.otp.simulation-mode=true
```

### 3. Run the application

```bash
mvn spring-boot:run
```

App starts on: `http://localhost:8080`

### 4. Test with Postman

Import `MoveKart_API.postman_collection.json` into Postman and follow the numbered requests in order:

1. Register customer → check console for OTP
2. Verify OTP → copy the JWT token (auto-saved to collection variable)
3. Register driver + vehicle
4. Create booking → see match scores
5. Confirm driver
6. Pay → create Razorpay order
7. Complete trip lifecycle

---

## API quick reference

### Auth flow
```
POST /api/auth/register        { fullName, phone, role, preferredLang }
POST /api/auth/send-otp        { phone }
POST /api/auth/verify-otp      { phone, otp }  → returns JWT token
```

### All protected requests
```
Authorization: Bearer <token>
```

### Booking lifecycle
```
POST   /api/bookings                          → create + get matches
POST   /api/bookings/{id}/confirm?vehicleId=X → lock driver
POST   /api/bookings/{id}/start?otp=XXXX     → driver starts trip
POST   /api/bookings/{id}/deliver             → trip complete
POST   /api/bookings/{id}/cancel              → cancel
GET    /api/bookings/my                       → customer history
GET    /api/bookings/driver                   → driver history
```

### Payment lifecycle
```
POST   /api/payments/order?bookingId=X        → create Razorpay order
POST   /api/payments/webhook                  → Razorpay calls this (register in dashboard)
POST   /api/payments/payout/{bookingId}       → release driver payout after delivery
GET    /api/payments/status/{bookingId}       → check payment status
```

---

## Matching engine — how scores are calculated

When a customer creates a booking, the engine scores every available driver (0–200 points):

| Factor | Points | Logic |
|---|---|---|
| Proximity | 0–80 | Closer to pickup = higher score |
| Driver rating | 0–50 | Rating × 10 (5.0 = 50 pts) |
| Experience | 0–50 | Completed trips (capped at 50) |
| Capacity fit | 0–20 | Penalises trucks much bigger than needed |

Top 5 drivers returned. Customer picks one.

---

## Fare estimation (tune for your district)

| Vehicle | Rate/km |
|---|---|
| Tata Ace | ₹18/km |
| Bolero Pickup | ₹22/km |
| Mini Truck | ₹28/km |
| Tempo | ₹32/km |
| Tractor | ₹20/km |
| Lorry | ₹40/km |
| Heavy Truck | ₹55/km |

Formula: `(distance × rate) + ₹200 loading fee + 10% platform commission`

---

## Deploying to AWS EC2

```bash
# 1. Build JAR
mvn clean package -DskipTests

# 2. Upload to EC2
scp -i your-key.pem target/movekart-v1-1.0.0.jar ec2-user@YOUR_EC2_IP:/home/ec2-user/

# 3. SSH and run
ssh -i your-key.pem ec2-user@YOUR_EC2_IP
java -jar movekart-v1-1.0.0.jar \
  --spring.datasource.url=jdbc:postgresql://YOUR_RDS_ENDPOINT:5432/movekart \
  --spring.datasource.password=YOUR_RDS_PASSWORD \
  --app.jwt.secret=YOUR_SECRET \
  --app.otp.simulation-mode=false
```

For production: use systemd to auto-restart the app on EC2 reboot.

---

## What to add next (V2)

- [ ] Live GPS tracking via WebSocket
- [ ] Push notifications (Firebase FCM)
- [ ] Driver Aadhaar + RC KYC (HyperVerge API)
- [ ] Agri-specific booking workflow
- [ ] Rating system after trip completion
- [ ] Admin dashboard (Spring Boot + React)
- [ ] Razorpay Route for actual driver bank payouts
- [ ] Docker image + AWS ECS deployment
