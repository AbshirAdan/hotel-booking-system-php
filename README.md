# Hotel Booking System

![PHP](https://img.shields.io/badge/Language-PHP-blue.svg)
![MySQL](https://img.shields.io/badge/Database-MySQL-green.svg)
![Bootstrap](https://img.shields.io/badge/Framework-Bootstrap-563D7C.svg)
![License](https://img.shields.io/badge/License-MIT-yellow.svg)

A comprehensive web-based hotel reservation and management system built with PHP and MySQL. This system allows customers to browse and book hotel rooms while providing administrators with tools to manage inventory, bookings, and financial reports.

## Description

This project is a complete hotel booking system that enables seamless reservation management for both customers and administrators. Customers can browse available rooms, make reservations, track their bookings, and submit reviews. Administrators have full control over room inventory, bookings, user management, and financial reporting.

## Table of Contents
- [Features](#features)
- [Technology Stack](#technology-stack)
- [Project Structure](#project-structure)
- [Database Schema](#database-schema)
- [Installation](#installation)
- [Usage](#usage)
- [Security Features](#security-features)
- [Screenshots](#screenshots)

## Features

### Customer Features
- User registration and authentication
- Browse available rooms with detailed information
- View room types (Single, Double, VIP)
- Make room reservations with check-in/check-out dates
- Track booking status (Pending, Confirmed, Cancelled)
- Submit reviews and ratings for completed stays
- View booking history and invoices
- Secure payment processing

### Admin Features
- Comprehensive dashboard with statistics
- Manage hotel rooms (Add, Edit, Delete)
- Monitor all bookings and their statuses
- Generate financial reports
- Review customer feedback and ratings
- Manage user accounts

## Technology Stack

- **Backend**: PHP 8.0+
- **Database**: MySQL/MariaDB
- **Frontend**: HTML5, CSS3, JavaScript
- **Framework**: Bootstrap 5
- **Icons**: Bootstrap Icons
- **Web Server**: Apache (XAMPP Compatible)

## Built With

This project was built using the following technologies and frameworks:

- [PHP](https://www.php.net/) - Server-side scripting language
- [MySQL](https://www.mysql.com/) - Relational database management system
- [Bootstrap](https://getbootstrap.com/) - Front-end component library
- [jQuery](https://jquery.com/) - JavaScript library
- [Font Awesome](https://fontawesome.com/) - Icon toolkit
- [XAMPP](https://www.apachefriends.org/index.html) - Local development environment

## Project Structure

```
hotel_booking_system/
├── admin/                 # Administrator panel
│   ├── dashboard.php      # Main dashboard with stats
│   ├── rooms.php          # Room management
│   ├── add_room.php       # Add new room
│   ├── edit_room.php      # Edit room details
│   ├── delete_room.php    # Delete room
│   ├── bookings.php       # Booking management
│   ├── reviews.php        # Customer reviews
│   └── reports.php        # Financial reports
├── auth/                  # Authentication system
│   ├── login.php          # User login
│   ├── register.php       # User registration
│   ├── logout.php         # User logout
│   └── forgot_password.php # Password recovery
├── customer/              # Customer portal
│   ├── home.php           # Homepage
│   ├── rooms.php          # Available rooms
│   ├── room_details.php   # Room details page
│   ├── book_room.php      # Room booking form
│   ├── my_bookings.php    # Booking history
│   ├── payment.php        # Payment processing
│   ├── payment_success.php # Success confirmation
│   ├── invoice.php        # Booking invoice
│   └── add_review.php     # Review submission
├── config/                # Configuration files
│   └── db.php             # Database connection
├── includes/              # Reusable components
│   ├── admin_sidebar.php  # Admin navigation
│   ├── customer_header.php # Customer header
│   └── footer.php         # Footer component
├── assets/                # Static assets
│   ├── css/               # Stylesheets
│   │   └── style.css      # Main stylesheet
│   └── images/            # Images and media
├── database/              # Database files
│   └── hotel_booking_db.sql # Database schema
└── index.php              # Entry point
```

## Database Schema

The system uses a relational database with the following tables:

### Users Table
- Stores user information (customers and admins)
- Fields: user_id, name, email, password, role, created_at

### Rooms Table
- Contains room inventory information
- Fields: room_id, room_number, room_type (Single/Double/VIP), price_per_night, status

### Bookings Table
- Tracks all room reservations
- Fields: booking_id, user_id, room_id, check_in_date, check_out_date, booking_status, created_at

### Payments Table
- Manages payment transactions
- Fields: payment_id, booking_id, amount, payment_method, payment_status, created_at

### Reviews Table
- Customer feedback and ratings
- Fields: review_id, user_id, room_id, rating (1-5), comment, created_at

### Seasons Table
- Seasonal pricing adjustments (future feature)
- Fields: season_id, season_name, start_date, end_date, price_multiplier

## Installation

1. **Prerequisites**
   - XAMPP (Apache, MySQL, PHP) or similar stack
   - Web browser
   - phpMyAdmin or MySQL client

2. **Setup Steps**
   ```bash
   # Clone the repository
   git clone https://github.com/yourusername/hotel-booking-system.git
   cd hotel-booking-system
   
   # Start Apache and MySQL servers in XAMPP Control Panel
   
   # Import the database:
   # 1. Open phpMyAdmin (http://localhost/phpmyadmin)
   # 2. Create new database named "hotel_booking_db"
   # 3. Import the SQL file from: database/hotel_booking_db.sql
   
   # Configure database connection:
   # Edit config/db.php with your database credentials
   ```

## Deployment

To deploy this application to a production server:

1. Upload all files to your web server
2. Create a MySQL database and import the schema from `database/hotel_booking_db.sql`
3. Update `config/db.php` with your production database credentials
4. Ensure proper file permissions are set
5. Set up SSL certificate for secure connections
6. Configure any URL rewriting rules if necessary

3. **Default Credentials**
   - Admin: admin@hotel.com / password
   - Customer: user@hotel.com / password
   
   > ⚠️ **Security Warning**: Change these default passwords immediately after installation for production environments.

## Running Tests

Currently, this project does not include automated tests. However, you can manually test the functionality by:

1. Creating a new user account
2. Logging in with different user roles
3. Testing all major features (booking, payment, administration)
4. Verifying database interactions work correctly

## Usage

### As a Customer
1. Register for an account or log in
2. Browse available rooms
3. Select dates and book a room
4. Complete payment process
5. Check booking status in "My Bookings"
6. Leave reviews after your stay

### As an Administrator
1. Log in with admin credentials
2. Access dashboard for system overview
3. Manage rooms through the admin panel
4. Monitor and update booking statuses
5. Review customer feedback
6. Generate reports for business insights

## Security Features

- **Password Hashing**: Uses PHP's password_hash() function
- **SQL Injection Prevention**: Prepared statements for all database queries
- **Session Management**: Secure session handling with regeneration
- **Input Validation**: Form validation and sanitization
- **Role-Based Access Control**: Separate admin and customer interfaces
- **CSRF Protection**: Built-in form security measures

## Screenshots

*Note: Sample screenshots would typically be placed here showing:*
- Homepage with room listings
- Login and registration pages
- Admin dashboard
- Booking management interface
- Payment processing page

## Contributing

Contributions are welcome! Here's how you can contribute to this project:

1. Fork the repository
2. Create a feature branch (`git checkout -b feature/AmazingFeature`)
3. Commit your changes (`git commit -m 'Add some AmazingFeature'`)
4. Push to the branch (`git push origin feature/AmazingFeature`)
5. Open a Pull Request

Please make sure to update tests as appropriate and follow the existing code style.

## Project Status

This project is actively maintained and welcomes contributions. The system is functional and ready for deployment, though additional features may be added in future releases.

## License

This project is licensed under the MIT License - see the [LICENSE](LICENSE) file for details.

MIT License

Permission is hereby granted, free of charge, to any person obtaining a copy
of this software and associated documentation files (the "Software"), to deal
in the Software without restriction, including without limitation the rights
to use, copy, modify, merge, publish, distribute, sublicense, and/or sell
copies of the Software, and to permit persons to whom the Software is
furnished to do so, subject to the following conditions:

The above copyright notice and this permission notice shall be included in all
copies or substantial portions of the Software.

THE SOFTWARE IS PROVIDED "AS IS", WITHOUT WARRANTY OF ANY KIND, EXPRESS OR
IMPLIED, INCLUDING BUT NOT LIMITED TO THE WARRANTIES OF MERCHANTABILITY,
FITNESS FOR A PARTICULAR PURPOSE AND NONINFRINGEMENT. IN NO EVENT SHALL THE
AUTHORS OR COPYRIGHT HOLDERS BE LIABLE FOR ANY CLAIM, DAMAGES OR OTHER
LIABILITY, WHETHER IN AN ACTION OF CONTRACT, TORT OR OTHERWISE, ARISING FROM,
OUT OF OR IN CONNECTION WITH THE SOFTWARE OR THE USE OR OTHER DEALINGS IN THE
SOFTWARE.

## Support

If you encounter any issues or have questions about this project:

- 🐛 **Bug Reports**: Open an issue on GitHub with the "bug" label
- 💡 **Feature Requests**: Open an issue on GitHub with the "enhancement" label
- ❓ **Questions**: Open a discussion in the Issues section
- 📧 **Contact**: Reach out to the project maintainer via GitHub profile

Please check the existing issues before opening a new one to avoid duplicates.

## Authors and Acknowledgment

- **Main Developer**: Hotel Booking System Development Team

Special thanks to everyone who contributed to this project through bug reports, pull requests, or feature suggestions.

## Acknowledgments

- Bootstrap team for the excellent CSS framework
- Font Awesome for the great icons
- The PHP community for extensive documentation and resources
- Stack Overflow for helping solve countless development challenges