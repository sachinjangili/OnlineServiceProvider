# Online Service Provider

**Java JSP/JDBC · MySQL · Service-booking web application**

This project models a system where customers find local service providers, request services and track bookings through role-based workflows.

## Features

- User and provider registration/login pages.
- Service discovery and provider listings for multiple categories.
- Service booking and order status workflows.
- Account management, reviews, chat pages and administrative views.
- Payment-related pages as a demonstration workflow, not a verified payment-gateway integration.

## Stack and architecture

| Layer | Technologies |
| --- | --- |
| Interface | HTML, CSS, JavaScript, JSP |
| Backend | Java JSP and JDBC, servlet container |
| Database | MySQL |

~~~mermaid
flowchart LR
  W[Browser] --> JSP[JSP pages and request handling]
  JSP --> JDBC[Shared JDBC configuration]
  JDBC --> DB[(MySQL)]
~~~

## Structure

~~~
index.html             landing page
login.html             login form
sign.html              registration
providers.jsp          provider listing
bookService.jsp        booking interface
orders.jsp             bookings
admin.jsp              admin view
chat.jsp / chatp.jsp   messaging views
WEB-INF/
  db-config.jspf       shared database connection
osp.txt                project database notes
~~~

## Local setup and database configuration

Prerequisites: Java, a compatible JSP servlet container (e.g. Tomcat), MySQL, the MySQL JDBC driver and the application's existing database schema. The repository does not include a complete build configuration or a verified executable migration.

~~~bash
git clone https://github.com/sachinjangili/OnlineServiceProvider.git
~~~

Deploy the repository in your existing JSP web application and provide the MySQL Connector/J driver. Use a dedicated database user with the permissions needed by the application.

The database connection reads settings from the servlet container's environment:

| Variable | Required | Value |
| --- | --- | --- |
| `OSP_DB_URL` | No | Defaults to `jdbc:mysql://localhost:3306/service_provider` |
| `OSP_DB_USER` | Yes | MySQL application username |
| `OSP_DB_PASSWORD` | Yes | MySQL application password |

Use a dedicated application database user with only the permissions the project needs. Never commit the database password or put it in JSP code.

For macOS (zsh), set the variables in your terminal before starting your existing Tomcat server from that same terminal:

```zsh
export OSP_DB_URL='jdbc:mysql://localhost:3306/service_provider'
export OSP_DB_USER='your_application_user'
read -s 'OSP_DB_PASSWORD?MySQL password: '
echo
export OSP_DB_PASSWORD
```

If you launch Tomcat from an IDE or service, configure the same variables in its run configuration or service environment instead. Restart the server after changing them. Use your existing MySQL schema and JDBC driver installation.

Check a database-backed page such as login or the provider listings after restart. If the variables are missing, the connection fails rather than using a built-in password.

**Security:** A password previously committed to Git must be considered exposed. Rotate it everywhere it is still valid. Removing it from current source does not remove older Git history. Never place the replacement password in the repository.


## Usage

Open the application's landing page through the servlet container, sign in using a development account, browse a provider listing, then exercise the booking and order-status flow.

The application uses JSP requests rather than a separate documented REST API. No verified live demo is currently listed.

## Next steps

- Add reproducible schema setup and a Maven or Gradle build.
- Extract database and business logic from JSP templates.
- Review password storage, session handling, access controls and input validation.
- Replace demo payment behavior with a clearly labeled mock or sandbox integration.
- Add tests and a small set of synthetic screenshots.
