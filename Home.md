# COOPERATIVE MANAGEMENT SYSTEM WITH PYTHON

## Database Connection:
The script uses the mysql.connector module to establish a connection to a MySQL database. This connection is essential for interacting with the database to perform various operations like storing member details, managing loans, and accessing administrative data.

### Main Functions:
**Start():** This function displays the main menu, allowing users to choose whether they want to interact as a member or a non-member.

**Members():** Displays options specific to registered members, such as registration, login, or returning to the main menu.

**Nonmembers():** Provides options for non-members, typically limited to loan-related activities.

**Admin():** Although currently commented out, this function likely provides access to administrative functions such as checking the cooperative's balance or managing member data.

### Member Operations:
**Reg():** Registers a new member by collecting their details (such as name, phone number, and address) and storing them in the database.

**Login():** Allows registered members to log in using their member ID and password. Upon successful login, members can access their account details and perform transactions like depositing money, taking loans, or repaying loans.

**Homepage():** After logging in, members are presented with a homepage displaying their account balance and options to deposit money, take or repay loans, and more.

**Deposit():** Enables members to deposit money into their account. The script likely includes validation to ensure the deposit amount is within limits and prompts for password authentication.

**Repay():** Allows members to repay an active loan. Similar to deposit(), this function may include validation and password authentication.

**Loan():** Enables members to take a loan, with different interest rates applied based on membership status.

### Non-member Operations:
Similar to member operations, but likely limited to taking loans and repaying loans. Non-members may have different interest rates or loan limits compared to registered members.

### Database Interactions:
The script interacts with a MySQL database to perform CRUD operations on tables such as member, Non-menmer, and ADMIN. This includes inserting new member data, updating account balances, and retrieving information for display.

### Authentication:
User authentication is performed using member IDs and passwords stored in the database. This ensures that only registered members can access their accounts and perform transactions.

### Error Handling:
Basic error handling is implemented to handle scenarios such as incorrect passwords, invalid inputs, or exceeded limits. This helps improve the user experience and prevents unexpected issues.

### Business Logic:
The script includes business logic such as applying interest rates on loans and deposits, limiting deposit amounts, and managing loan repayments. This ensures that financial operations are conducted correctly and in line with cooperative policies.

Testing/Execution:
The login() function is called at the end of the script to initiate its execution. This allows users to start interacting with the cooperative management system by logging in and accessing their accounts.
