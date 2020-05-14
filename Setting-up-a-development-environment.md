## Prerequisites:

* [PostgreSQL](http://www.postgresql.org/)
* [PHP 5.3](http://php.net/) or greater, with [PostgreSQL extension support](http://php.net/manual/en/book.pgsql.php).

## Installing

1. Put the source code in a Web-accessible directory:
<pre>git clone https://github.com/fabacab/pat-facebook.git
cd pat-facebook
git submodule update --init</pre>
1. Register a new Facebook application by clicking "Create New App" at [your Facebook Developers app dashboard](https://developers.facebook.com/apps).
1. Copy the new app's "App ID/API Key" and "App Secret" values to the `FACEBOOK_APP_ID` and `FACEBOOK_SECRET` environment variables, respectively, accessible to your Web server. For instance, if you're using Apache:
<pre>echo "SetEnv FACEBOOK_APP_ID your_app_id" >> .htaccess
echo "SetEnv FACEBOOK_SECRET your_secret" >> .htaccess</pre>
1. Create the database and database tables:
<pre>psql
CREATE DATABASE predator_alert_tool_development;
\c predator_alert_tool_development;
CREATE TABLE incidents (
  id            BIGSERIAL PRIMARY KEY,
  reporter_id   BIGINT,
  reportee_id   BIGINT NOT NULL,
  report_title  VARCHAR(255),
  report_text   TEXT NOT NULL,
  report_visibility VARCHAR(255) NOT NULL,
  contactable   VARCHAR(255) NOT NULL,
  report_date   TIMESTAMP WITH TIME ZONE NOT NULL DEFAULT NOW()
);
CREATE TABLE user_preferences (
  fbid                      BIGINT NOT NULL PRIMARY KEY,
  notify_on_same_reportee   BOOLEAN NOT NULL DEFAULT TRUE,
  notify_on_friend_reported BOOLEAN NOT NULL DEFAULT TRUE,
  user_timezone_name        VARCHAR(50) NOT NULL DEFAULT 'UTC'
);
</pre>
1. Set a `DATABASE_URL` environment variable accessible your Web server to a connection string for your new PostgreSQL database. For instance, if you're using Apache:
<pre>echo "SetEnv DATABASE_URL postgres://YOUR_PSQL_USER@localhost/predator_alert_tool_development" >> .htaccess</pre>
