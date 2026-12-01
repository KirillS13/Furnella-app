# 🍕 Furnella — Pizzeria Order Automation & Notification System

Backend API for the **Furnella** pizzeria online ordering platform, built with Go (Echo) using Cloud Firestore as the primary database and a real-time dual-channel customer notification system (Firebase Cloud Messaging + SMS via Infobip).

---

## ✨ Key Features

- **Order Management:** Atomic order creation via Firestore transactions, order listing, and dynamic status updates (`PENDING`, `ACCEPTED`, `REJECTED`).
- **Menu Catalog:** Fast retrieval of up-to-date dishes and menu items.
- **Smart Asynchronous Notifications (FCM + SMS):**
  - Upon order status changes, a background goroutine dispatches both a Push notification (Web/Mobile) and a fallback/duplicate SMS.
  - Built-in token validation protects the pipeline against ungranted browser/device permissions (`undefined`, `token_permission_denied`).
- **Automated Data Cleanup:** Scheduled/on-demand batch deletion of outdated orders (older than 24 hours) in Firestore.

---

## 🛠 Tech Stack

- **Language:** Go 1.22+
- **Web Framework:** [Labstack Echo v4](https://echo.labstack.com/)
- **Database:** Google Cloud Firestore
- **Push Notifications:** Firebase Cloud Messaging (Firebase Admin Go SDK v4)
- **SMS Gateway:** [Infobip API Go SDK v3](https://github.com/infobip-community/infobip-api-go-sdk)
- **Deployment:** Render (Continuous Deployment from the `main` branch)

---

## 📁 Project Structure

```text
├── cmd/
│   └── api/              # Application entry point (main.go)
├── internal/
│   ├── handlers/         # HTTP request handlers (Echo handlers)
│   ├── model/            # Data models (OrderModel, UserModel, PizzaModel)
│   ├── requests/         # Incoming request DTOs and validation
│   └── services/         # Business logic (OrderService, FCM & Infobip integrations)
├── go.mod
└── go.sum
```

---

## 🚀 Installation & Local Setup

### 1. Clone the repository
```bash
git clone https://github.com/KirillS13/Furnella-app.git
cd Furnella-app
```

### 2. Install dependencies
```bash
go mod download
```

### 3. Configure environment variables
Create a `.env` file in the root directory (or configure environment variables in your Render dashboard) with your credentials:

```env
PORT=10000

# Firebase / Firestore
FIREBASE_CREDENTIALS_PATH=./serviceAccountKey.json
# or JSON string containing your Firebase service account credentials

# Infobip SMS API
INFOBIP_BASE_URL=https://api.infobip.com
INFOBIP_API_KEY=your_infobip_api_key
INFOBIP_SENDER=447491163443
```

### 4. Run the server
```bash
go run ./cmd/api
```
The server will start at `http://localhost:10000`.

---

## 📡 Core API Endpoints

| Method | Endpoint | Description |
| :--- | :--- | :--- |
| `GET` | `/menu` | Retrieve the list of all pizzas and menu items |
| `GET` | `/orders` | Retrieve all current orders |
| `POST` | `/orders` | Create a new order and link the verified phone number to the user profile |
| `PATCH` | `/orders/:id/status` | Update order status (`PENDING`, `ACCEPTED`, `REJECTED`) and notify the customer |

### Example Request Body for Status Update (`PATCH`)
```json
{
  "status": "ACCEPTED"
}
```
When triggered, the customer automatically receives the notification:
> **Furnella 🍕**: *«Ваш заказ принят и уже готовится! 👨‍🍳»*

---

## 📦 Deployment on Render

The project is configured for automatic builds and deployments on every `git push` to the `main` branch:
- **Build Command:** `go build -o main ./cmd/api`
- **Start Command:** `./main`
