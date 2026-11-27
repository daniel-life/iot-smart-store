# SmartStore

An ASP.NET Web Forms e-commerce and inventory management system built with C# and SQL Server. It has separate portals for administrators, employees and customers.

> Group project by Group 3.

## Features

### Admin portal
- Create, view, update and delete user accounts
- Assign roles (Admin, Employee, Customer)

### Employee portal
- Inventory management: add, view, update and delete products
- Order management: create, view, update and delete supplier/stock orders
- Order history tracking for orders that have arrived
- Email confirmation sent when an order is placed

### Customer portal
- Browse store products and view product details
- Shopping cart (add and remove items)
- View past purchases
- Manage account details
- Contact page

### General
- Role-based login with session authentication
- Forgot-password flow with a verification code sent by email
- Centralised exception logging to `App_Data/ErrorLog.txt` with a friendly error page
- Responsive UI with Bootstrap 4

## Tech Stack

| Layer      | Technology                                         |
|------------|----------------------------------------------------|
| Framework  | ASP.NET Web Forms, .NET Framework 4.7.2            |
| Language   | C#                                                 |
| Database   | Microsoft SQL Server (LocalDB / Azure SQL)         |
| Front end  | Bootstrap 4.6, jQuery 3.4, Bootstrap Icons, Remix Icon |
| Email      | `System.Net.Mail` (SMTP)                           |
| IDE        | Visual Studio                                      |

## Architecture

The solution follows a 3-tier architecture:

```
SmartStore/
├── SmartStore.sln
├── DataAccessLayer/        # Data models and SQL queries (ADO.NET)
│   ├── Account.cs
│   ├── Arrived.cs          # Order history (arrived orders)
│   ├── Inv_Product.cs      # Inventory products
│   ├── Order.cs
│   └── Store_Product.cs    # Products shown in the customer store
├── BusinessLogicLayer/     # Validation and business rules
│   ├── AccountBLL.cs
│   ├── ArrivedBLL.cs
│   ├── Inv_ProductBLL.cs
│   ├── OrderBLL.cs
│   ├── Store_ProductBLL.cs
│   └── ExceptionUtility.cs # Error logging
└── InventoryCRUD/          # Web application (presentation layer)
    ├── AdminSite.Master    # Admin layout
    ├── EmployeeSite.Master # Employee layout
    ├── CustomerSite.Master # Customer layout
    ├── LoginTest.aspx      # Login page
    ├── *.aspx              # Feature pages
    └── App_Data/           # Local database files and error log
```

### Main database tables
- `AccountsTable`: user accounts and roles
- `Inventory`: inventory products
- `Product`: store products
- `Orders`: stock orders
- `Order_History`: completed/arrived orders

## Getting Started

### Prerequisites
- Visual Studio 2019 or later with the **ASP.NET and web development** workload
- .NET Framework 4.7.2
- SQL Server LocalDB (installed with Visual Studio) or an Azure SQL database

### Setup
1. Clone the repository:
   ```bash
   git clone https://github.com/<your-username>/SmartStore.git
   ```
2. Open `SmartStore/SmartStore.sln` in Visual Studio.
3. Restore NuGet packages (right-click the solution, then **Restore NuGet Packages**).
4. Configure the connection strings in `InventoryCRUD/Web.config` and `DataAccessLayer/app.config`:
   ```xml
   <connectionStrings>
     <add name="AzureDBConnString"
          connectionString="Data Source=<server>;Initial Catalog=<database>;User ID=<user>;Password=<password>"
          providerName="System.Data.SqlClient" />
   </connectionStrings>
   ```
5. Configure the SMTP email settings used in `BusinessLogicLayer/OrderBLL.cs` and `InventoryCRUD/ForgetPassword.aspx.cs` with your own email account (an app password is recommended).
6. Set `InventoryCRUD` as the startup project and press **F5** to run.

> **Note:** Do not commit real database passwords or email credentials. Keep them out of source control, for example in a separate config file listed in `.gitignore`.

## Usage

1. Open the login page (`LoginTest.aspx`).
2. Sign in with an account. You'll be redirected based on your role:
   - **Admin** → `Admin.aspx`
   - **Employee** → `Employee.aspx`
   - **Customer** → `Customer.aspx`
3. If you forget your password, use **Forgot Password** to get a verification code by email.

## Team

- Daniel Cheong
- Darren Leow 
- Firdaus
- Ming Wei

## License

This project was created for educational purposes.
