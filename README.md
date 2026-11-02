# 🛍️ Veloura - E-commerce Fashion Platform

> A modern fashion e-commerce system with an AI Chatbot & RAG

## 👥 Team Members

| Full Name | Student ID |
|-----------|------|
| **Dương Ngọc Linh Đan** | 2374802010091 |
| **Võ Ngọc Phú** | 2374802010390 |
| **Lê Tấn Nguyên** | 2374802010354 |
| **Dương Chí Thiện** | 2374802010468 |
| **Nguyễn Thanh Sơn** | 2374802010436 |

---

## 📋 Project Overview

**Veloura** is a full-stack fashion e-commerce platform built with modern technologies and integrated with an intelligent AI Chatbot that uses RAG (Retrieval-Augmented Generation) to give customers product advice.

### 🎯 Goals
- Build a complete e-commerce system with a smooth shopping experience
- Integrate an intelligent AI Chatbot that helps customers search for and choose products
- Multi-role management: Admin, Staff, Customer with clear permissions
- Multiple payment methods: COD, Stripe, VNPay
- Blog system and product reviews

---

## 🏗️ System Architecture

### **Frontend** (React + Vite)
```
client/
├── src/
│   ├── components/          # UI Components
│   │   ├── Header.jsx
│   │   ├── Navbar.jsx
│   │   ├── ChatWidget.jsx   # AI Chatbot Widget
│   │   └── admin/           # Admin Components
│   ├── pages/               # Page Components
│   │   ├── Home.jsx
│   │   ├── Collection.jsx
│   │   ├── ProductDetails.jsx
│   │   ├── Cart.jsx
│   │   ├── PlaceOrder.jsx
│   │   ├── Blogs.jsx
│   │   ├── Testimonial.jsx
│   │   └── admin/           # Admin Pages
│   ├── context/             # React Context
│   │   ├── ShopContext.jsx
│   │   └── ChatContext.jsx
│   └── assets/              # Images & Data
```

### **Backend** (FastAPI + MongoDB)
```
fastapi-backend/
├── app/
│   ├── config/              # Configuration
│   │   ├── database.py      # MongoDB connection
│   │   ├── cloudinary.py    # Image upload
│   │   └── settings.py      # Environment variables
│   ├── models/              # Pydantic Models
│   │   ├── user.py
│   │   ├── product.py
│   │   ├── order.py
│   │   ├── blog.py
│   │   └── chat.py
│   ├── routes/              # API Endpoints
│   │   ├── user_routes.py
│   │   ├── admin_routes.py
│   │   ├── product_routes.py
│   │   ├── order_routes.py
│   │   ├── chat_routes.py   # AI Chatbot API
│   │   └── ...
│   ├── middleware/          # Authentication
│   │   ├── auth_user.py
│   │   └── auth_admin.py
│   ├── services/            # Business Logic
│   │   ├── rag_service.py   # RAG Vector Search
│   │   └── embeddings.py    # Gemini Embeddings
│   └── utils/               # Helper Functions
│       ├── auth.py          # JWT & Password
│       ├── vnpay_helper.py  # VNPay Payment
│       └── email.py         # Email Service
├── mongodb_collections/     # Sample Data
├── scripts/                 # Utility Scripts
└── main.py                  # FastAPI App
```

---

## 🚀 Technologies Used

### **Frontend Technologies**
| Technology | Version | Purpose |
|-----------|-----------|----------|
| **React** | 19.1.0 | UI Library |
| **Vite** | 6.3.5 | Build Tool |
| **React Router** | 7.6.1 | Routing |
| **Axios** | 1.10.0 | HTTP Client |
| **Tailwind CSS** | 3.4.17 | Styling |
| **React Icons** | 5.5.0 | Icon Library |
| **Swiper** | 11.2.8 | Image Slider |
| **Recharts** | 3.4.1 | Charts (Admin) |
| **React Hot Toast** | 2.5.2 | Notifications |
| **Lucide React** | 0.554.0 | Modern Icons |

### **Backend Technologies**
| Technology | Version | Purpose |
|-----------|-----------|----------|
| **FastAPI** | 0.115.0 | Web Framework |
| **Motor** | 3.6.0 | Async MongoDB Driver |
| **PyMongo** | 4.9.1 | MongoDB ODM |
| **Pydantic** | 2.9.2 | Data Validation |
| **Python-Jose** | 3.3.0 | JWT Authentication |
| **Passlib** | 1.7.4 | Password Hashing |
| **Cloudinary** | 1.41.0 | Image Upload |
| **Stripe** | 11.1.0 | Payment Gateway |
| **FastAPI-Mail** | 1.4.1 | Email Service |
| **Google Generative AI** | 0.8.3 | Gemini API (AI) |

### **Database & AI**
- **MongoDB Atlas** - NoSQL Database with Vector Search
- **Google Gemini** - AI Model (text-embedding-004, gemini-1.5-flash)
- **RAG (Retrieval-Augmented Generation)** - Intelligent AI Chatbot

---

## ✨ Key Features

### 🛒 **E-commerce Core**
-  Browse the product list with filter, sort, and search
-  Product details with images, description, and reviews
-  Real-time shopping cart with quantity updates
-  Wishlist
-  Checkout with COD, Stripe, VNPay
-  Real-time order tracking
-  User profile management

### 🤖 **AI Chatbot (RAG)**
-  Intelligent chatbot for product advice
-  Product search using natural language
-  Vector Search with MongoDB Atlas
-  Embeddings from Google Gemini (768 dimensions)
-  Responses from Gemini 1.5 Flash
-  Context from Products, Blogs, Categories

### 👔 **Admin/Staff Management**
-  Dashboard with statistics and charts
-  Product management (CRUD)
-  Order management and status updates
-  Category management
-  Blog management (create, edit, delete, publish)
-  Testimonial management (review approval)
-  Customer management
-  Detailed revenue reports
-  Admin vs Staff permissions

### 🔐 **Authentication & Security**
-  JWT Authentication (httponly cookies)
-  Password hashing with bcrypt
-  Email verification
-  Role-based access control (Admin/Staff/Customer)
-  Secure payment integration

### 💳 **Payment Integration**
-  Cash on Delivery (COD)
-  Stripe Payment Gateway
-  VNPay (Vietnamese Payment)
-  Payment verification & webhooks

### 📧 **Email Service**
-  Welcome email after registration
-  Email verification
-  Order confirmation emails
-  SMTP integration (Gmail)

### 📝 **Blog System**
-  Create and manage blog posts
-  Categories for blogs
-  Publish/Draft status
-  Featured images
-  Search and filter blogs

### ⭐ **Reviews & Testimonials**
-  Product reviews (1-5 stars)
-  Customer testimonials
-  Admin approval of testimonials

---

## 🔧 Installation & Running the Project

### **1. Prerequisites**
```bash
# Install Node.js (v18+)
node --version

# Install Python (v3.9+)
python3 --version

# Install MongoDB or use MongoDB Atlas
```

### **2. Clone Repository**
```bash
git clone https://github.com/Yui-Mika/Clothing-website.git
cd Clothing-website
```

### **3. Setup Backend**
```bash
cd fastapi-backend

# Create a virtual environment
python3 -m venv venv
source venv/bin/activate  # macOS/Linux
# venv\Scripts\activate   # Windows

# Install dependencies
pip install -r requirements.txt

# Create the .env file from the template
cp .env.example .env

# Edit .env with your own settings
nano .env
```

**.env configuration:**
```env
# MongoDB
MONGODB_URL=mongodb+srv://<username>:<password>@cluster.mongodb.net/
DATABASE_NAME=veloura

# JWT
JWT_SECRET=your-super-secret-jwt-key-change-this
JWT_ALGORITHM=HS256
ACCESS_TOKEN_EXPIRE_MINUTES=10080

# Cloudinary
CLOUDINARY_CLOUD_NAME=your-cloud-name
CLOUDINARY_API_KEY=your-api-key
CLOUDINARY_API_SECRET=your-api-secret

# Stripe
STRIPE_SECRET_KEY=sk_test_your-stripe-key
STRIPE_WEBHOOK_SECRET=whsec_your-webhook-secret

# VNPay
VNPAY_TMN_CODE=your-vnpay-tmn-code
VNPAY_HASH_SECRET=your-vnpay-hash-secret
VNPAY_URL=https://sandbox.vnpayment.vn/paymentv2/vpcpay.html
VNPAY_RETURN_URL=http://localhost:8000/api/order/vnpay/callback

# Google Gemini AI
GEMINI_API_KEY=your-gemini-api-key
GEMINI_MODEL=gemini-1.5-flash
GEMINI_EMBEDDING_MODEL=models/text-embedding-004

# Email (Gmail SMTP)
SMTP_USER=your-email@gmail.com
SMTP_PASSWORD=your-app-password
SMTP_FROM_EMAIL=your-email@gmail.com

# Frontend URL
FRONTEND_URL=http://localhost:5173

# Admin credentials
ADMIN_EMAIL=admin@veloura.com
ADMIN_PASSWORD=admin123
```

**Import sample data:**
```bash
# Import collections into MongoDB
cd mongodb_collections
# See the instructions in mongodb_collections/README.md

# Generate vector embeddings for RAG
cd ../scripts
python3 regenerate_embeddings.py
```

**Run the Backend:**
```bash
cd ..
python3 -m uvicorn main:app --reload --host 0.0.0.0 --port 8000
```

Backend runs at: http://localhost:8000
API Docs: http://localhost:8000/docs

### **4. Setup Frontend**
```bash
# Open a new terminal
cd client

# Install dependencies
npm install

# Create a .env file (if needed)
echo "VITE_API_URL=http://localhost:8000" > .env

# Run the frontend
npm run dev
```

Frontend runs at: http://localhost:5173

---

## 🔑 Sample Accounts

### **Admin Account**
- Email: `admin@veloura.com`
- Password: `admin123`
- Permissions: Full access (all features)

### **Staff Account**
- Email: `staff@veloura.com`
- Password: `staff123`
- Permissions: Manage products, orders, blogs

### **Customer Account**
- Email: `john.doe@example.com`
- Password: `password123`

---

## 📡 API Endpoints

### **Authentication**
```
POST   /api/user/register        # Customer registration
POST   /api/user/login           # Customer login
POST   /api/user/logout          # Logout
GET    /api/user/profile         # View profile
POST   /api/admin/login          # Admin/staff login
```

### **Products**
```
GET    /api/product/list         # Product list
GET    /api/product/{id}         # Product details
POST   /api/product/add          # Add product [Staff]
PUT    /api/product/{id}         # Update product [Staff]
DELETE /api/product/{id}         # Delete product [Staff]
```

### **Orders**
```
POST   /api/order/cod            # Place COD order
POST   /api/order/stripe         # Place Stripe order
POST   /api/order/vnpay          # Place VNPay order
GET    /api/order/user           # User's orders
GET    /api/order/list           # All orders [Staff]
PUT    /api/order/{id}/status    # Update status [Staff]
```

### **AI Chatbot**
```
POST   /api/chat                 # Chat with AI
POST   /api/chat/stream          # Chat with streaming response
```

### **Blogs**
```
GET    /api/blog/list            # Blog list
GET    /api/blog/{id}            # Blog details
POST   /api/blog/add             # Add blog [Staff]
PUT    /api/blog/{id}            # Update blog [Staff]
DELETE /api/blog/{id}            # Delete blog [Staff]
```

### **Reviews**
```
POST   /api/review/add           # Add review
GET    /api/review/product/{id}  # Product reviews
```

Full reference: http://localhost:8000/docs

---

## 🤖 AI Chatbot RAG System

### **How It Works**

1. **User sends a question** → "Find cheap men's t-shirts"

2. **Generate Embedding** → Gemini text-embedding-004 converts the query into a 768-dimensional vector

3. **Vector Search** → MongoDB Atlas searches for similar products using cosine similarity

4. **Retrieve Context** → Gets the top 5 most relevant products

5. **Build Prompt** → Combines query + context + conversation history

6. **Generate Response** → Gemini 1.5 Flash generates a natural answer in Vietnamese

7. **Return Answer** → Returns a list of products with name, price, and link

### **Vector Search Setup**

MongoDB Atlas Vector Search configuration details: [`MONGODB_VECTOR_SEARCH_SETUP.md`](fastapi-backend/MONGODB_VECTOR_SEARCH_SETUP.md)

**Vector Indexes:**
- `vector_index_products` - 768 dimensions, cosine similarity
- `vector_index_blogs` - 768 dimensions, cosine similarity
- `vector_index_categories` - 768 dimensions, cosine similarity

### **AI Models**
- **Embedding**: `text-embedding-004` (768 dimensions)
- **Generation**: `gemini-1.5-flash` (fast, cost-effective)

---

## 🗄️ Database Schema

### **Collections**

#### **users**
```javascript
{
  _id: ObjectId,
  name: String,
  email: String (unique),
  password: String (hashed),
  role: "customer" | "staff" | "admin",
  isActive: Boolean,
  isVerified: Boolean,
  cartData: Object,
  createdAt: Date
}
```

#### **products**
```javascript
{
  _id: ObjectId,
  name: String,
  description: String,
  price: Number,
  discount: Number,
  image: [String],
  category: String,
  subCategory: String,
  sizes: [String],
  bestseller: Boolean,
  embedding: [Number],  // 768-dim vector
  createdAt: Date
}
```

#### **orders**
```javascript
{
  _id: ObjectId,
  userId: ObjectId,
  items: [{ productId, name, price, quantity, size }],
  amount: Number,
  address: Object,
  status: "Order Placed" | "Packing" | "Shipped" | "Delivered",
  paymentMethod: "COD" | "Stripe" | "VNPay",
  payment: Boolean,
  createdAt: Date
}
```

#### **blogs**
```javascript
{
  _id: ObjectId,
  title: String,
  content: String,
  category: String,
  author: String,
  image: String,
  isPublished: Boolean,
  embedding: [Number],  // 768-dim vector
  createdAt: Date
}
```

---

## 📊 Admin Features

### **Dashboard**
- Revenue overview
- Sales charts over time
- Top-selling products
- Recent orders

### **Product Management**
- Add new products with Cloudinary image upload
- Edit product information
- Delete products
- Manage categories, sizes, bestsellers

### **Order Management**
- View all orders
- Filter by status
- Update order status
- View order details

### **Blog Management**
- Create new blogs with an editor
- Upload featured image
- Publish/Draft status
- Categories for blogs

### **Reports**
- Revenue by day/month/year
- Top customers
- Best-selling products
- Export CSV

---

## 🔒 Security Features

- **JWT Authentication** - Secure token-based auth
- **HTTP-only Cookies** - Prevent XSS attacks
- **Password Hashing** - Bcrypt with salt
- **CORS Protection** - Whitelist domains
- **Input Validation** - Pydantic models
- **SQL Injection Prevention** - MongoDB queries
- **Rate Limiting** - Prevent abuse
- **Secure Payment** - PCI-compliant gateways

---

## 🚢 Deployment

### **Backend (FastAPI)**
```bash
# Production mode
uvicorn main:app --host 0.0.0.0 --port 8000

# With Gunicorn (recommended)
gunicorn main:app -w 4 -k uvicorn.workers.UvicornWorker --bind 0.0.0.0:8000
```

### **Frontend (React)**
```bash
# Build production
npm run build

# Preview production build
npm run preview

# Deploy to Vercel/Netlify
vercel deploy --prod
```

### **Environment Variables**
- Use `.env` for development
- Use server environment variables for production
- **Do not commit .env to Git**

---

## 📚 References

### **Backend Documentation**
- [FastAPI Documentation](https://fastapi.tiangolo.com/)
- [MongoDB Motor](https://motor.readthedocs.io/)
- [Google Gemini API](https://ai.google.dev/docs)
- [Stripe API](https://stripe.com/docs/api)
- [VNPay Documentation](https://sandbox.vnpayment.vn/apis/)

### **Frontend Documentation**
- [React Documentation](https://react.dev/)
- [Vite Guide](https://vitejs.dev/guide/)
- [Tailwind CSS](https://tailwindcss.com/docs)
- [React Router](https://reactrouter.com/)

### **AI & RAG**
- [RAG Explained](https://www.promptingguide.ai/techniques/rag)
- [MongoDB Vector Search](https://www.mongodb.com/docs/atlas/atlas-vector-search/vector-search-overview/)
- [Text Embeddings](https://ai.google.dev/docs/embeddings_guide)

---

## 🤝 Contributing

If you would like to contribute to the project:

1. Fork repository
2. Create a new branch (`git checkout -b feature/AmazingFeature`)
3. Commit changes (`git commit -m 'Add some AmazingFeature'`)
4. Push to branch (`git push origin feature/AmazingFeature`)
5. Open Pull Request

---

## 📝 License

MIT License - See the [LICENSE](LICENSE) file for more details.

---

## 📞 Contact

If you have any questions or feedback about the project, please contact us via:

- **GitHub Issues**: [Create an issue](https://github.com/Yui-Mika/Clothing-website/issues)
- **Email**: support@veloura.com

---

## 🎉 Acknowledgments

- [FastAPI](https://fastapi.tiangolo.com/) - Modern Python web framework
- [React](https://react.dev/) - UI library
- [MongoDB](https://www.mongodb.com/) - NoSQL database
- [Google Gemini](https://ai.google.dev/) - AI models
- [Cloudinary](https://cloudinary.com/) - Media management
- [Stripe](https://stripe.com/) - Payment processing
- [Tailwind CSS](https://tailwindcss.com/) - Utility-first CSS

---

<div align="center">

**Built with ❤️ by the Veloura Team**

⭐ Star this project if you find it useful!

</div>
