# Steps only a person can do

These parts of All's Well have no API, so an agent can't do them. Give the person each step that applies, with the project's own names filled in. Paths are relative to the All's Well base URL (default `https://alls-well.io`). Most need an Owner or Admin of the team.

## Connect a server

With the All's Well MCP server, `create-server` registers the server and returns the same install command. Use these steps when it isn't available.

The server agent reports disk usage, services, packages and reboots, and alerts when the server stops reporting.

1. Open **Servers**, then **Add server** (`/servers/create`). Name it after the host (for example `shop-prod-1`) and pick how often it reports. The team's plan sets how many servers it can add and how often they can report (see `/pricing`).
2. The server's page shows one install command, of this shape:

   ```bash
   curl -fsSL https://alls-well.io/agent/install.sh | sudo bash -s -- --url "https://alls-well.io/agent/<server token>" --interval 300
   ```

3. Run it on the server as root. It needs Linux (or another Unix) with bash, curl and cron, and sends a first report straight away.
4. Re-running the same command updates the agent. `... | sudo bash -s -- --uninstall` removes it.

The URL in the command is that server's credential: don't commit it.

## Connect WordPress sites

The plugin reports WordPress, plugin and theme versions, available updates and site health.

1. Install the plugin on each site from the WordPress.org directory: **Plugins, Add New**, search for "All's Well", or run `wp plugin install alls-well --activate`. WordPress.org then serves its updates. You can also deploy it with the site's code, from https://wordpress.org/plugins/alls-well/ or `/downloads/alls-well-wordpress.zip`.
2. Connect a site with the button (plugin 1.4 or later). A WordPress administrator does this in a browser:
   1. In WordPress, open **Settings, All's Well** and click **Connect to All's Well**. Until the site connects, a notice on the Dashboard offers the same button.
   2. Sign in to All's Well, or create a free account there and confirm the email address.
   3. Choose the team (you must be its Owner or an Admin) and, if you like, who gets alerts. Then click **Connect site**.
   4. WordPress shows "Connected", and the site appears under **Sites**. Nothing is copied by hand.
3. For many sites, or sites set up from code or a deploy script, use the team enrolment key instead:
   1. On **Sites** (`/sites`), under **Connect many sites**, create the team enrolment key (`amk_…`). It is shown once and can only add sites.
   2. Give it to each site, in any one of these ways:

      ```php
      // wp-config.php, kept out of version control or read from the environment
      define( 'ALLS_WELL_KEY', 'amk_…' );
      ```

      ```bash
      wp alls-well connect amk_…
      ```

      Or paste it under **Connect with a site token or enrolment key instead** in **Settings, All's Well**.
   3. With the constant, the site registers itself on its next page load.
4. The team's plan sets how many sites it can connect (see `/pricing`). Past that, connecting is refused until an Owner upgrades or a site is removed; reconnecting a site the team already has always works.
5. Connecting a new site also adds an `http` monitor on its home page and an `ssl` monitor, unless the team already has one of that kind on the same host or the plan has no room left. They are named after the site, not with the project's prefix, so the sync neither adopts nor prunes them: don't add the same checks to the manifest, or the site is checked twice. `list-monitors` shows them. A site that misses three reports in a row also goes down and alerts the team.

## Connect Craft CMS sites

The plugin reports Craft, plugin and Composer package versions, and checks such as dev mode in production. It needs Craft 5 and PHP 8.2 or later.

1. Install it from the Plugin Store: in the control panel, open **Plugin Store**, search for "All's Well" and install it (https://plugins.craftcms.com/alls-well). Or install it with Composer from the project's folder, and deploy as usual:

   ```bash
   composer require agilepixel/craft-alls-well
   php craft plugin/install alls-well
   ```

   In the codebase you can do this step yourself: installing is recorded in project config, so the next deploy installs it in each environment. Connecting still needs a person, or the site token in the environment.

2. Connect the site with the button. A Craft administrator does this in a browser:
   1. In the control panel, open **Utilities → All's Well** and click **Connect to All's Well**.
   2. Sign in to All's Well, or create a free account there and confirm the email address.
   3. Choose the team (you must be its Owner or an Admin) and, if you like, who gets alerts. Then click **Connect site**.
   4. The utility shows the site as connected, and it appears under **Sites**.
3. Or connect it with the site token from `create-site` or the site's page in All's Well: paste it into **Utilities → All's Well**, under **Connect with a site token or enrolment key instead**, or run `php craft alls-well/connect`, which asks for it, or set `ALLS_WELL_TOKEN` in `.env`. For many sites, set the team enrolment key as `ALLS_WELL_KEY` in each site's `.env`.
4. **Add the cron line.** Craft has no scheduler of its own, so the plugin reports every hour from cron, run as the web server's user. **Utilities → All's Well** shows the line with the project's path, such as `17 * * * * php /path/to/project/craft alls-well/report`. Until it runs, a visit can send a report that's due on some servers, but not behind full-page caching or on servers that stop PHP with the page. There, a site without cron reports when it connects and then stops, and All's Well emails the team's owners and admins rather than alerting that it's down.
5. Name each environment with `CRAFT_ENVIRONMENT`, such as `production`, so a copy of the database elsewhere can't report as this site. If the primary site's Base URL isn't the site's address, or depends on the request, also set `ALLS_WELL_SITE_URL`. If this All's Well isn't at `https://alls-well.io`, set `ALLS_WELL_URL` before connecting.
6. As with WordPress, connecting adds an `http` and an `ssl` monitor for the site unless the team already has them, and the plan sets how many sites the team can connect.

## Connect Laravel and PHP apps

The PHP package, `agilepixel/alls-well-php`, reports the app's PHP, framework and database versions, every Composer package it runs, and its checks: in Laravel, its configuration, queues and scheduler. It needs PHP 7.3 or later, and Laravel 8 to 13 for the Laravel integration.

1. In the codebase, add the package yourself, and add the settings to `.env.example` with empty values:

   ```bash
   composer require agilepixel/alls-well-php
   ```

   ```dotenv
   ALLS_WELL_TOKEN=
   ALLS_WELL_SITE_URL=
   ```

2. Where the app runs, a person sets `ALLS_WELL_TOKEN` to the site token from `create-site` or the site's page in All's Well, and `ALLS_WELL_SITE_URL` to the public address unless `APP_URL` already is it. A report from any other address is refused. For many apps, set the team enrolment key as `ALLS_WELL_KEY` instead. If config is cached, run `php artisan config:cache` again.
3. **Laravel:** run `php artisan alls-well:install` there. It publishes `config/alls_well.php`, creates the `alls_well_state` table, connects and sends the first report. Reports go out every hour from Laravel's scheduler, so cron must run `* * * * * cd /path/to/app && php artisan schedule:run >> /dev/null 2>&1`. `php artisan alls-well:status` shows how it's set up and sends nothing.
4. **Other PHP apps** report from cron: also set `ALLS_WELL_STATE_PATH`, run `cd /path/to/app && vendor/bin/alls-well connect` once as the user cron runs as, then add `17 * * * * cd /path/to/app && vendor/bin/alls-well report`.
5. Local and testing environments never report. As with other sites, connecting adds an `http` and an `ssl` monitor unless the team already has them, and the plan sets how many sites the team can connect.

## Status page and badges

With the All's Well MCP server, `create-status-page`, `set-status-page-domain` and `verify-status-page-domain` do steps 1 and 2. A badge has no tool.

1. **Status pages, New status page** (`/status-pages/create`): name it, make it public, and add the monitors customers care about.
2. For a custom domain such as `status.example.com`, add the two DNS records the edit page shows: a CNAME to the All's Well host and a TXT record at `_alls-well.status.example.com`. Then click **Verify domain**.
3. A badge works only for a monitor on a public status page. Its ID is in the API (`GET /api/v1/monitors`):

   ```markdown
   [![Storefront status](https://alls-well.io/badge/48213)](https://alls-well.io/status/northwind)
   ```

## Maintenance windows

**Maintenance** (`/maintenance-windows`) skips checks for one monitor, or all of the team's, between two times. Use it for planned downtime. A zero-downtime deploy doesn't need one; a deploy that runs `php artisan down` does. To pause a single monitor from a script instead, set `"is_active": false` in the manifest and apply, or call `POST /api/v1/monitors/{id}/toggle`.

## Let checks through bot protection

If checks fail with 401, 403 or 429 while the site works in a browser, a WAF, Cloudflare or the host's bot protection is blocking them. The failing monitor's page in All's Well names the provider and lists the IP addresses checks come from.

- Allow-list those IP addresses, or
- allow the user agent `AllsWell/1.0 AgileMonitor/1.0 (+https://alls-well.io)`.

Behind Cloudflare, an agent with the `cloudflare-allowlist` skill can add the rule itself, through the Cloudflare MCP server, the CLI or the API, so this step isn't left to the person.

## Confirm alert email addresses

Each new email contact, and each one whose address changed, gets an email from All's Well asking the person at that address to confirm. Until they click **Confirm alerts** on the page it links to, that contact gets no alerts. Tell each person to expect it, and to check spam if it doesn't arrive; it goes at most once every 10 minutes per address. **This wasn't me** declines the address for good on that team, and tells whoever added it. To alert an address that declined by mistake, an Owner or Admin adds it again on **Alert contacts** (`/contacts`).

## Production secrets

Set these wherever the app, its scheduler and CI run, never in the repository:

- `ALLS_WELL_PING_*`: from the `.alls-well.env` file that `apply --env-file .alls-well.env` writes
- every `${VAR}` the manifest uses (webhook URLs, bot tokens, basic-auth passwords)
- `ALLS_WELL_TOKEN`, only where the sync runs (a developer's machine or a CI secret)

## Replace a token

Tokens don't expire. To replace one, for example after it was shared: create a new token in **Settings, API tokens**, switch every place that uses it, then revoke the old one.
