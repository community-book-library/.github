# 📚 Neighborhood Book Exchange

Borrowing and lending books with your neighbors is now easier than ever. This platform is designed to foster **intellectual excellence** by connecting communities through a shared love for reading.

---

## 🌟 Key Features

* **Secure Authentication:** Stateless JWT (JSON Web Token) implementation for secure, scalable session management.
* **Verified Onboarding:** Authenticated first-time login utilizing an OTP (One-Time Password) system.
* **Community Management:** Full CRUD (Create, Read, Update, Delete) functionality for neighborhood book communities.
* **Automated Manager Assignment:** Utilizes Spring **WebClient** for seamless service-to-service communication to assign managers to communities.

## 🏗 Architectural Principles ** TBD

## 🛠 Tech Stack

| Category | Technologies |
| :--- | :--- |
| **Backend** | Java, Spring Boot, Spring Security |
| **Persistence** | MySQL, JPA |
| **Caching & Messaging** | Redis, Apache Kafka |
| **DevOps & Infrastructure** | Docker, AWS ECS, AWS ECR |
| **Monitoring** | Amazon CloudWatch |

---

## 🚀 API Documentation

The following core APIs have been implemented:

### Authentication & Identity
* `POST /api/register` - Create a new user account.
* `POST /api/send-otp` - Trigger a verification code.
* `POST /api/verify-otp` - Validate the OTP for the first login.
* `POST /api/login` - Authenticate and receive a stateless JWT.

### Community & Management
* `GET /api/community` - List all available communities.
* `POST /api/community` - Create a new book-sharing group.
* `PUT /api/community/{id}` - Update community details.
* `DELETE
