# Online Service Provider

A JSP/JDBC application using MySQL.

## Database configuration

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
