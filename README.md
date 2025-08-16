# E-Commerce Store with QR Code Payment System

A complete e-commerce website built with Python Flask, featuring an admin dashboard, product management, and a QR code-based advance payment system.

## 🚀 Features

### Customer Features
- **User Registration & Authentication**: Secure user accounts with login/logout functionality
- **Product Browsing**: Browse products by category with detailed product pages
- **Shopping Cart**: Add/remove products with real-time cart management
- **QR Code Payment System**: 
  - ₹100 advance payment required for all orders
  - QR code scanning for payment
  - UTR number submission
  - Payment screenshot upload
  - Payment verification by admin
- **Order Management**: 
  - Complete order history
  - Order status tracking
  - Payment status monitoring
- **Responsive Design**: Mobile-friendly interface using Bootstrap 5

### Admin Features
- **Admin Dashboard**: Overview of orders, products, and pending payments
- **Product Management**: Add, edit, and delete products
- **Order Management**: View all orders with customer details
- **Payment Verification**: Verify customer payments with UTR and screenshot
- **Order Status Updates**: Update order status (pending, processing, shipped, delivered)
- **Payment Status Tracking**: Monitor payment verification status

## 🛠️ Technology Stack

- **Backend**: Python Flask
- **Database**: SQLite with SQLAlchemy ORM
- **Authentication**: Flask-Login
- **Frontend**: Bootstrap 5, Font Awesome icons
- **File Upload**: Payment screenshot storage
- **Payment System**: QR Code-based advance payment

## 📋 Requirements

- Python 3.7+
- Flask
- Flask-SQLAlchemy
- Flask-Login
- Werkzeug

## 🚀 Installation & Setup

1. **Clone or download the project files**

2. **Install dependencies**:
   ```bash
   pip install -r requirements.txt
   ```

3. **Run the application**:
   ```bash
   python app.py
   ```

4. **Access the website**:
   - Open your browser and go to: `http://localhost:5000`

## 👤 Default Admin Account

- **Username**: `admin`
- **Password**: `admin123`
- **Email**: `admin@example.com`

## 💳 Payment System

### How it Works:
1. **Customer places order** → Order is created with "pending" status
2. **Redirected to payment page** → QR code is displayed for ₹100 advance payment
3. **Customer scans QR code** → Pays ₹100 using their preferred payment app
4. **Customer submits payment details**:
   - UTR number (required)
   - Payment screenshot (required)
5. **Admin verifies payment** → Reviews UTR and screenshot
6. **Payment verified** → Order status changes to "pending" (ready for processing)
7. **Remaining amount** → Collected on delivery

### Payment Flow:
```
Order Placement → QR Code Payment → UTR + Screenshot → Admin Verification → Order Processing
```

## 📁 Project Structure

```
├── app.py                          # Main Flask application
├── requirements.txt                # Python dependencies
├── templates/                      # HTML templates
│   ├── base.html                   # Base template
│   ├── home.html                   # Homepage
│   ├── login.html                  # Login page
│   ├── register.html               # Registration page
│   ├── cart.html                   # Shopping cart
│   ├── checkout.html               # Checkout page
│   ├── payment.html                # QR code payment page
│   ├── order_confirmation.html     # Order confirmation
│   ├── my_orders.html              # Customer order history
│   └── admin/                      # Admin templates
│       ├── dashboard.html          # Admin dashboard
│       ├── products.html           # Product management
│       ├── orders.html             # Order management
│       └── order_detail.html       # Detailed order view
├── static/                         # Static files
│   └── payment_screenshots/        # Payment screenshot uploads
└── instance/                       # Database files
    └── ecommerce.db               # SQLite database
```

## 🔧 Configuration

### Database
- **Type**: SQLite
- **Location**: `instance/ecommerce.db`
- **Auto-creation**: Database and tables are created automatically on first run

### File Upload
- **Payment Screenshots**: Stored in `static/payment_screenshots/`
- **Max File Size**: 16MB
- **Allowed Formats**: JPG, PNG, GIF

### Security
- **Password Hashing**: Werkzeug security
- **Session Management**: Flask sessions
- **Admin Access**: Protected routes with login required

## 📊 Database Models

### User
- `id`, `username`, `email`, `password_hash`, `is_admin`, `created_at`

### Product
- `id`, `name`, `description`, `price`, `image_url`, `category`, `stock`, `created_at`

### Order
- `id`, `order_number`, `user_id`, `total_amount`, `advance_paid`, `remaining_amount`
- `status`, `shipping_address`, `phone`, `utr_number`, `payment_screenshot`
- `payment_verified`, `created_at`

### OrderItem
- `id`, `order_id`, `product_id`, `quantity`, `price`

## 🔄 Order Status Flow

1. **pending** → Order created, waiting for payment
2. **payment_pending** → Payment submitted, waiting for admin verification
3. **pending** → Payment verified, ready for processing
4. **processing** → Order being prepared
5. **shipped** → Order shipped to customer
6. **delivered** → Order delivered successfully
7. **cancelled** → Order cancelled

## 🎯 Key Features Explained

### QR Code Payment System
- **Advance Payment**: Fixed ₹100 advance for all orders
- **QR Code Display**: Placeholder for your actual QR code
- **UTR Tracking**: Unique Transaction Reference for payment verification
- **Screenshot Upload**: Payment confirmation proof
- **Admin Verification**: Manual verification of payments

### Admin Dashboard
- **Statistics**: Total products, orders, users, pending payments
- **Quick Actions**: Direct links to manage products and orders
- **Recent Orders**: Latest orders with payment status
- **Payment Verification**: Easy verification interface

### Customer Experience
- **Seamless Flow**: Order → Payment → Confirmation
- **Status Tracking**: Real-time order and payment status
- **Order History**: Complete order history with details
- **Payment Instructions**: Clear guidance for QR code payment

## 🛡️ Security Features

- **Password Hashing**: Secure password storage
- **Session Management**: Secure user sessions
- **Admin Protection**: Admin-only routes
- **File Upload Security**: Secure file handling
- **Input Validation**: Form validation and sanitization

## 🔧 Customization

### Adding Your QR Code
Replace the placeholder in `templates/payment.html`:
```html
<!-- Replace this with your actual QR code image -->
<img src="your-qr-code-image.jpg" alt="Payment QR Code">
```

### Modifying Payment Amount
Change the advance payment amount in `app.py`:
```python
advance_amount = 100.0  # Change this value
```

### Adding Payment Methods
Extend the payment system by adding more payment options in the payment template.

## 🚨 Troubleshooting

### Common Issues:

1. **Database Errors**:
   - Delete `instance/ecommerce.db` and restart the application
   - Database will be recreated automatically

2. **Payment Screenshot Not Displaying**:
   - Check if `static/payment_screenshots/` directory exists
   - Verify file permissions

3. **Admin Access Issues**:
   - Default admin credentials: `admin` / `admin123`
   - Check if admin user exists in database

4. **File Upload Errors**:
   - Ensure `static/payment_screenshots/` directory is writable
   - Check file size (max 16MB)

### Error Messages:
- **"Payment verification required"**: Admin needs to verify payment
- **"Order not found"**: Check order ID in URL
- **"Access denied"**: Login required or insufficient permissions

## 📞 Support

For issues or questions:
1. Check the troubleshooting section above
2. Verify all dependencies are installed
3. Ensure database is properly initialized
4. Check file permissions for uploads

## 🔄 Updates & Maintenance

### Regular Tasks:
- Monitor payment verifications
- Update product inventory
- Review order statuses
- Backup database regularly

### Future Enhancements:
- Email notifications
- SMS alerts
- Multiple payment methods
- Inventory management
- Sales analytics
- Customer reviews

---

**Note**: This is a development version. For production use, consider:
- Using a production WSGI server (Gunicorn, uWSGI)
- Implementing HTTPS
- Using a production database (PostgreSQL, MySQL)
- Adding email verification
- Implementing rate limiting
- Adding comprehensive logging
