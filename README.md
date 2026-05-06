# Cloud-Based User Management System

A Java desktop application (NetBeans) that manages users locally through a GUI while storing data and assets in the cloud. Runs as a desktop client and connects to AWS RDS for relational data and AWS S3 for user assets.

## Features
- Desktop GUI (Swing/JavaFX) for user management
- User registration, login, password reset
- Role-based access control (Admin, User, etc.)
- Create / Read / Update / Delete (CRUD) for users
- Profile photo/document upload to AWS S3
- Audit logging of critical actions (login, create, update, delete)
- Configurable connection to AWS RDS and S3

## Tech Stack
- Language: Java (JDK 8+)
- IDE / Build: NetBeans (project files included), Maven
- GUI: Swing (NetBeans form support)
- DB: AWS RDS (MySQL / PostgreSQL supported)
- Storage: AWS S3 for user assets
- Authentication: Local session management within the app

## Prerequisites
- Java JDK 8 or later
- NetBeans IDE
- Maven
- AWS account with:
  - S3 bucket and IAM user/role with S3 access
  - RDS instance (MySQL or PostgreSQL) with connection credentials
- Environment variables or config file for DB and AWS credentials

## Quick Start

1. Clone repository
   ```
   git clone <repo-url>
   cd cloud-user-management-desktop
   ```

2. Open project in NetBeans
   - File → Open Project → select the cloned project.

3. Configure application properties (src/main/resources/config.properties or similar):
   - Database:
     - db.url=jdbc:mysql://<rds-endpoint>:3306/<db_name>
     - db.username=<db_user>
     - db.password=<db_password>
   - AWS S3:
     - aws.accessKeyId=<AWS_ACCESS_KEY_ID>
     - aws.secretAccessKey=<AWS_SECRET_ACCESS_KEY>
     - aws.region=<AWS_REGION>
     - aws.s3.bucket=<S3_BUCKET_NAME>
   - GUI and app settings (bcrypt cost, file size limits)

4. Build and run from NetBeans
   - Right-click project → Run
   - Or from command line:
     ```
     mvn clean package
     java -jar target/cloud-user-management-desktop.jar
     ```

5. Initialize database
   - Run included migration SQL (src/main/resources/db/migration.sql) or let ORM/JDBC create schema.
   - Create initial admin via SQL or first-run setup wizard.

## Configuration Options
- DB engines: MySQL, PostgreSQL (change JDBC URL and driver)
- Storage backend: AWS S3 (default); could be adapted to other object stores
- GUI toolkit: Swing (default) or JavaFX (optional)
- Credentials: prefer IAM roles / AWS credentials in environment or Secrets Manager

## Security Notes
- Use secure network configuration for RDS (VPC, restricted inbound rules).
- Use HTTPS endpoints for any remote APIs the app accesses.
- Store AWS credentials securely; prefer IAM roles where possible.
- Use strong BCrypt cost factor for password hashing.

## Project Structure (example)
- src/main/java
  - com.example.usermgmt
    - ui (frames, panels, controllers)
    - service (business logic)
    - repository (DB access)
    - model
    - security
    - aws (S3 client wrapper)
- src/main/resources
  - config.properties
  - db/migration.sql
- nbproject (NetBeans project files)
- pom.xml

## User Flows (desktop)
- Login screen → main dashboard (list users, search)
- Admin: create/update/delete users, assign roles
- User: view and edit own profile, upload profile photo
- Audit view: view audit logs (admin)

## API/DB Contracts (example)
- Users table: id, username, email, password_hash, role, created_at, updated_at
- Audit table: id, user_id, action, target_id, timestamp, details
- S3 object key format: users/{userId}/photos/{filename}

## Deployment & Distribution
- Build runnable jar via Maven.
- Package native installers with jpackage if desired.
- Configure application to use environment-specific config (properties file or command-line args) for DB/S3 credentials.
- For corporate deployments, distribute via IT with preconfigured settings or an installer.

## Contributing
- Fork, create a branch, add tests, submit a pull request.
- Follow code style and include unit tests for new functionality.
