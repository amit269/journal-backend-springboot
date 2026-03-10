# 📓 Journal App Backend

A secure, production-ready REST API backend for a multi-user journaling 
application built with Java Spring Boot.

## 🛠 Tech Stack

- **Java** + **Spring Boot**
- **MongoDB Atlas** — cloud database
- **Spring Security** + **JWT** — authentication & authorization
- **Redis** — caching
- **JavaMailSender** — email notifications
- **Spring Scheduler** — automated background tasks
- **Maven** — build tool

## ✨ Features

- ✅ User registration & login with JWT token authentication
- ✅ Role-based access control — USER and ADMIN roles
- ✅ Full CRUD operations for journal entries
- ✅ Each user can only access their own entries (secure)
- ✅ Admin panel to manage all users
- ✅ Live Weather API integration
- ✅ Automated email notifications via Spring Scheduler
- ✅ Application-level caching with AppCache
- ✅ Custom JWT filter for stateless request validation

## 📁 Project Structure
```
src/
├── Controller/      # REST API endpoints
├── Service/         # Business logic
├── Repository/      # Database layer
├── Entity/          # MongoDB document models
├── Config/          # Spring Security config
├── Filter/          # JWT filter
├── Cache/           # App cache
└── Utilities/       # JWT utility
```

## 🔗 API Endpoints

| Method | Endpoint | Access | Description |
|--------|----------|--------|-------------|
| POST | `/public/signup` | Public | Register new user |
| POST | `/public/login` | Public | Login & get JWT token |
| GET | `/journal` | User | Get all journal entries |
| POST | `/journal` | User | Create new entry |
| GET | `/journal/id/{id}` | User | Get entry by ID |
| PUT | `/journal/id/{id}` | User | Update entry |
| DELETE | `/journal/id/{id}` | User | Delete entry |
| GET | `/admin/all-users` | Admin | Get all users |

## ⚙️ How to Run Locally

**1. Clone the repo**
```bash
git clone https://github.com/amit269/journal-backend-springboot.git
cd journal-backend-springboot
```

**2. Create `application-local.properties`** in `src/main/resources/`:
```properties
spring.data.mongodb.uri=YOUR_MONGODB_URI
weather.api.key=YOUR_WEATHER_API_KEY
spring.mail.username=YOUR_EMAIL
spring.mail.password=YOUR_APP_PASSWORD
```

**3. Run the app**
```bash
mvn spring-boot:run
```

**4. Test APIs using Postman at:**
```
http://localhost:8080
```

## 🔐 Security
- Passwords encrypted with BCrypt
- JWT token expires in 50 minutes
- Sensitive credentials managed via local properties file (not committed)

## 👨‍💻 Author
**Amit Chouhan**  
[LinkedIn](https://www.linkedin.com/in/amit-chouhan-b81529172/) | 
[GitHub](https://github.com/amit269)
