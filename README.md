# Troubleshooting a PostgreSQL Connection

![SadServers scenario 7, Bucharest, Connecting to Postgres](screenshots/01_scenario.png) ![The time limit for the lab was 15 minutes.](screenshots/02_time_limit.png)

In the Bucharest lab on SadServers, a web application lost access to PostgreSQL after an authentication change. I traced the problem to the order of two rules in `pg_hba.conf`.

## Reproducing the error

I used `psql` to connect to the `app1` database as `app1user`. I specified `127.0.0.1` so my test would use TCP just like the application.

![PostgreSQL rejected the connection from 127.0.0.1 for app1user and the app1 database.](screenshots/03_connection_rejected.png)

PostgreSQL answered on port `5432` with “`pg_hba.conf rejects connection`.” That told me the request reached the server and pointed me to the file I needed to inspect.

## Finding the rule that blocked the connection

I could still sign in as `postgres` through a local socket. PostgreSQL checks `local` rules for socket connections and `host` rules for TCP connections. I ran `SHOW hba_file` to locate the active configuration file.

![SHOW hba_file returned /var/lib/postgresql/17/main/pg_hba.conf.](screenshots/04_active_config.png)

I used `grep` to filter out comments and blank lines while keeping the original line numbers.

![Line 9 rejects all IPv4 connections before PostgreSQL can reach the rule for app1user on line 12.](screenshots/05_authentication_rules.png)

I found a rule on **line 12** that matched the database, username and IP address. Then I spotted the problem on **line 9**. It rejected the entire IPv4 range (`0.0.0.0/0`), which includes `127.0.0.1`. PostgreSQL stops at the [first matching rule](https://www.postgresql.org/docs/17/auth-pg-hba-conf.html), so it never reached line 12.

## Correcting the rule order

In Nano, I moved the rule for `app1user` above the rule that rejected all IPv4 connections. That let me make an exception for one user, one database and one address.

**Before the move.** The general rejection rule came first.

![The original Nano view shows the IPv4 reject rule on line 9 and the rule for app1user on line 12.](screenshots/06_original_rule_order.png)

**After the move.** The application rule came first and still used `trust`.

![The application rule has moved to line 9 and still uses trust at this point.](screenshots/07_reordered_rules.png)

With `trust`, my test could pass even with the wrong password. I changed the authentication method to [`scram-sha-256`](https://www.postgresql.org/docs/17/auth-password.html) so PostgreSQL would verify the password. I saved this rule in `pg_hba.conf`.

```text
host      app1      app1user      127.0.0.1/32      scram-sha-256
```

## Verifying the fix

I ran `pg_reload_conf()` to apply the change without restarting PostgreSQL. I repeated the original connection test and used `echo $?` to check the exit code. This time, `psql` returned `0`, confirming that the connection succeeded.

![The reload returned t. After the same connection test, echo $? returned 0.](screenshots/08_successful_connection.png)

I ran the SadServers check and passed the lab in **9 minutes and 13 seconds**.

![SadServers confirmed the solution was correct in 9 minutes and 13 seconds.](screenshots/09_lab_result.png)

*Colby Hinchy*

[Word version](docs/PostgreSQL_Troubleshooting.docx)
