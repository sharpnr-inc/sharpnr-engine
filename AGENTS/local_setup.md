# Local setup

How to run `sharpnr-engine` on your own machine (Linux, macOS or Windows).

When you finish, the engine runs on `localhost:8080`, and nginx serves it at
`https://api.sharpnr.test` with a certificate your browser trusts.

```
Browser ──HTTPS──▶ nginx :443  (*.sharpnr.test, mkcert certificate)
                     ├── api.sharpnr.test    ──▶ sharpnr-engine :8080 ──┬──▶ PostgreSQL :5432
                     │                                                  └──▶ Redis :6379
                     └── <app>.sharpnr.test  ──▶ web app dev server :69xx
```

## Why HTTPS and `*.sharpnr.test`

`curl http://localhost:8080` works, but a browser session only works through
`https://<something>.sharpnr.test`:

- The auth, signup and CSRF cookies are set with `Secure`, `SameSite=None` and
  `Domain=.sharpnr.test` ([config/cookieConfig.go](../config/cookieConfig.go)).
  A browser drops them on plain HTTP or on any other domain, so you would
  never stay logged in.
- CORS and the WebSocket origin check only accept the `https://<app>.sharpnr.test`
  origins listed in [config/cors.go](../config/cors.go).

That is why this guide sets up local domains, a trusted certificate and nginx.

---

## 1. Install the tools

| Tool               | Version                                       | Used for                                     |
| ------------------ | --------------------------------------------- | -------------------------------------------- |
| Go                 | 1.25 or newer (see `go.mod`); the team uses 1.26 | building and running the engine           |
| PostgreSQL         | 16 or newer (migrations verified on 18)       | main database                                |
| Redis              | 7 or newer, or Valkey                         | cache and short-lived data such as signup OTPs |
| golang-migrate CLI | v4.19.1, built with the `postgres` tag        | creating and managing migrations             |
| nginx              | any recent version                            | HTTPS reverse proxy for `*.sharpnr.test`     |
| mkcert             | 1.4 or newer                                  | locally trusted HTTPS certificate            |
| Git, GNU make      | any                                           | source code, `make` shortcuts                |

Install them for your OS below, then do [Go tools](#go-tools-every-os).

### Arch Linux

```bash
sudo pacman -S --needed go postgresql valkey nginx mkcert nss make git

# First time only: create the PostgreSQL data directory
sudo -iu postgres initdb -D /var/lib/postgres/data

sudo systemctl enable --now postgresql valkey nginx
```

Arch ships Valkey instead of Redis. Valkey is an open-source fork of Redis
that speaks the same protocol, and the engine works with it unchanged.
Wherever this guide says `redis-cli`, use `valkey-cli`.

### Ubuntu / Debian

```bash
sudo apt update
sudo apt install -y postgresql redis-server nginx mkcert libnss3-tools make git curl
sudo systemctl enable --now postgresql redis-server nginx
```

The Go package in apt is usually too old. Install the official build:

```bash
GO_VERSION=1.26.2   # or the latest from https://go.dev/dl
curl -fsSLO "https://go.dev/dl/go${GO_VERSION}.linux-amd64.tar.gz"
sudo rm -rf /usr/local/go
sudo tar -C /usr/local -xzf "go${GO_VERSION}.linux-amd64.tar.gz"
echo 'export PATH=$PATH:/usr/local/go/bin:$HOME/go/bin' >> ~/.bashrc
source ~/.bashrc
```

Ubuntu 24.04 ships PostgreSQL 16. On older releases, install a newer version
from the official repository: https://www.postgresql.org/download/linux/ubuntu/

### macOS (Homebrew)

```bash
brew install go postgresql@18 redis nginx mkcert nss
brew services start postgresql@18
brew services start redis

# Versioned PostgreSQL formulas don't put psql on your PATH
echo 'export PATH="$(brew --prefix postgresql@18)/bin:$PATH"' >> ~/.zshrc
echo 'export PATH="$PATH:$HOME/go/bin"' >> ~/.zshrc
source ~/.zshrc
```

You start nginx later, in step 7.

### Windows

Windows does have a hosts file (step 5), and most of the tools run natively.
Redis is the exception: it has no official Windows build, so you run it
in WSL.

Install from PowerShell:

```powershell
winget install --id GoLang.Go
winget install --id Git.Git
winget install --id FiloSottile.mkcert
winget install --id ezwinports.make
```

If an ID isn't found, look it up with `winget search <name>`.

Install the rest by hand:

- **PostgreSQL**: run the installer from https://www.postgresql.org/download/windows/.
  Keep port `5432` and write down the password you set for the `postgres` user.
  `psql` is in `C:\Program Files\PostgreSQL\<version>\bin`. Add that folder to
  your `PATH`, or use **SQL Shell (psql)** from the Start menu.
- **nginx**: download the Windows zip from https://nginx.org/en/download.html
  and extract it to `C:\nginx`.
- **Redis** in WSL. In an Administrator PowerShell:

  ```powershell
  wsl --install -d Ubuntu
  ```

  Restart Windows if asked, then open **Ubuntu** from the Start menu and run:

  ```bash
  sudo apt update && sudo apt install -y redis-server
  sudo service redis-server start
  ```

  WSL forwards `localhost`, so the engine reaches Redis at `127.0.0.1:6379`
  from Windows. Keep the Ubuntu window open while you work. After a Windows
  restart, open it and run `sudo service redis-server start` again.

  If you already use Docker Desktop, you can run this instead:
  `docker run -d --name sharpnr-redis --restart unless-stopped -p 127.0.0.1:6379:6379 redis:7`

Run `make` and the other Unix-style commands in **Git Bash** (it comes with
Git), because the Makefile uses Unix commands. PowerShell versions are given
where they matter.

### Docker alternative for PostgreSQL and Redis (any OS)

If you'd rather not install PostgreSQL and Redis on your machine:

```bash
docker run -d --name sharpnr-postgres --restart unless-stopped \
  -e POSTGRES_USER=sharpnr -e POSTGRES_PASSWORD=sharpnr_dev -e POSTGRES_DB=sharpnrdb \
  -p 127.0.0.1:5432:5432 -v sharpnr-pg:/var/lib/postgresql postgres:18

docker run -d --name sharpnr-redis --restart unless-stopped \
  -p 127.0.0.1:6379:6379 redis:7
```

These create the same user and database as step 3, so you can skip steps 3
and 4. Stop any PostgreSQL or Redis already installed on your machine first,
or the ports will collide.

### Go tools (every OS)

```bash
go install -tags postgres github.com/golang-migrate/migrate/v4/cmd/migrate@v4.19.1
```

The `-tags postgres` flag matters. Without it the CLI has no PostgreSQL
driver and fails with `unknown driver postgres`. A CLI installed this way
reports its version as `dev`, which is expected.

Optional:

```bash
go install github.com/air-verse/air@latest                             # hot reload (make watch)
go install github.com/swaggo/swag/cmd/swag@v1.16.4                     # regenerate Swagger docs
go install github.com/golangci/golangci-lint/v2/cmd/golangci-lint@latest  # make lint
```

Keep `swag` at v1.16.4. It must match the `swaggo/swag` version in `go.mod`,
or the generated `docs/` won't compile.

These tools install into `$(go env GOPATH)/bin`, usually `~/go/bin`, or
`%USERPROFILE%\go\bin` on Windows. Make sure that folder is on your `PATH`.

---

## 2. Get the code

```bash
git clone https://github.com/sharpnr-inc/sharpnr-engine.git
cd sharpnr-engine
go mod download
```

Run every later command from the repository root. The engine loads
`.env.development`, `migrations/` and `email_templates/` by relative path.

---

## 3. Create the database

Open `psql` as an admin user:

| OS               | Command                                                           |
| ---------------- | ----------------------------------------------------------------- |
| Linux            | `sudo -u postgres psql`                                           |
| macOS (Homebrew) | `psql postgres`                                                   |
| Windows          | `psql -U postgres -h localhost` (enter the installer password)    |

Create a user and a database it owns:

```sql
CREATE ROLE sharpnr WITH LOGIN PASSWORD 'sharpnr_dev';
CREATE DATABASE sharpnrdb OWNER sharpnr;
\q
```

- The user needs a password, because the engine refuses to start with an
  empty `DB_PASSWORD`. You can pick your own password; use the same one in
  step 8.
- The user doesn't need to be a superuser. Owning the database is enough to
  run every migration (verified on PostgreSQL 18).
- Don't create any tables yourself. The engine applies all migrations when
  it starts (step 9).

Check that the login works:

```bash
psql "postgres://sharpnr:sharpnr_dev@localhost:5432/sharpnrdb" -c "select current_user;"
```

---

## 4. Check Redis

```bash
redis-cli ping
```

You should see `PONG`. On Windows, run this in the Ubuntu (WSL) terminal. With
Docker, run `docker exec sharpnr-redis redis-cli ping`.

If it isn't running, start it:

| Where             | Command                                                  |
| ----------------- | -------------------------------------------------------- |
| Ubuntu / Debian   | `sudo systemctl start redis-server`                      |
| Arch              | `sudo systemctl start valkey`                            |
| macOS             | `brew services start redis`                              |
| Windows (WSL)     | `sudo service redis-server start`                        |

A default local install has no password, so leave `REDIS_PASSWORD` empty.

---

## 5. Map the local domains (hosts file)

`.test` is a reserved top-level domain that never resolves on the internet,
so you point each name at your own machine in the hosts file:

| OS            | Hosts file                                |
| ------------- | ----------------------------------------- |
| Linux, macOS  | `/etc/hosts` (edit with `sudo`)           |
| Windows       | `C:\Windows\System32\drivers\etc\hosts`   |

On Windows, open Notepad with **Run as administrator**, then use **File → Open**
on the path above. Set the file filter to **All files**, or the file won't show.

Hosts files don't support wildcards, so add one line per name. The engine
itself only needs `api.sharpnr.test`. Add the others for the web apps you run:

```
127.0.0.1 sharpnr.test
127.0.0.1 api.sharpnr.test
127.0.0.1 auth.sharpnr.test
127.0.0.1 iam.sharpnr.test
127.0.0.1 hr.sharpnr.test
127.0.0.1 accounting.sharpnr.test
127.0.0.1 orchestrator.sharpnr.test
127.0.0.1 hospitality.sharpnr.test
127.0.0.1 healthcare.sharpnr.test
127.0.0.1 cables.sharpnr.test
127.0.0.1 silo.sharpnr.test
127.0.0.1 folio.sharpnr.test
127.0.0.1 sharpcrm.sharpnr.test
127.0.0.1 cortex.sharpnr.test
127.0.0.1 marketplace.sharpnr.test
127.0.0.1 stockwave.sharpnr.test
127.0.0.1 administration.sharpnr.test
127.0.0.1 docs.sharpnr.test
```

On Windows, flush the DNS cache afterwards with `ipconfig /flushdns`.

Check: `ping api.sharpnr.test` should get replies from `127.0.0.1`.

---

## 6. Create a trusted HTTPS certificate

mkcert creates a local certificate authority, adds it to your system's trust
store, and signs certificates with it. Browsers then accept
`https://*.sharpnr.test` without warnings.

```bash
mkcert -install
```

Restart your browser afterwards.

- **Firefox and Chrome on Linux** need `nss` (Arch) or `libnss3-tools`
  (Ubuntu) installed **before** you run `mkcert -install`. The install
  commands in step 1 already include it.
- **Firefox on Windows**: open `about:config` and set
  `security.enterprise_roots.enabled` to `true`.

Then create the certificate where nginx will read it. Include both names,
because a wildcard certificate doesn't cover the bare `sharpnr.test`:

**Linux**

```bash
cd /tmp
mkcert -cert-file _wildcard.sharpnr.test.pem -key-file _wildcard.sharpnr.test-key.pem \
  "*.sharpnr.test" sharpnr.test
sudo mkdir -p /etc/nginx/certs
sudo mv _wildcard.sharpnr.test.pem _wildcard.sharpnr.test-key.pem /etc/nginx/certs/
```

**macOS**

```bash
mkdir -p "$(brew --prefix)/etc/nginx/certs" && cd "$(brew --prefix)/etc/nginx/certs"
mkcert -cert-file _wildcard.sharpnr.test.pem -key-file _wildcard.sharpnr.test-key.pem \
  "*.sharpnr.test" sharpnr.test
```

**Windows (PowerShell)**

```powershell
mkdir C:\nginx\certs; cd C:\nginx\certs
mkcert -cert-file _wildcard.sharpnr.test.pem -key-file _wildcard.sharpnr.test-key.pem "*.sharpnr.test" sharpnr.test
```

Keep the mkcert CA private. `mkcert -CAROOT` shows its folder, and anyone
with the `rootCA-key.pem` file in it can create certificates your machine
trusts. Never share or commit that file.

---

## 7. Configure nginx

Create a file named `sharpnr.conf` with the content below. It belongs inside
nginx's `http { }` block, so where you save it depends on your OS:

| OS              | Where to save it                                                                                           |
| --------------- | ---------------------------------------------------------------------------------------------------------- |
| Ubuntu / Debian | `/etc/nginx/conf.d/sharpnr.conf` (already included by the default config)                                  |
| Arch            | `/etc/nginx/sharpnr.conf`, then add `include sharpnr.conf;` inside `http { }` in `/etc/nginx/nginx.conf`   |
| macOS           | `$(brew --prefix)/etc/nginx/servers/sharpnr.conf` (already included by the default config)                 |
| Windows         | `C:\nginx\conf\sharpnr.conf`, then add `include sharpnr.conf;` inside `http { }` in `C:\nginx\conf\nginx.conf` |

Change the certificate paths if yours differ:

- **macOS**: `/opt/homebrew/etc/nginx/certs/...` on Apple Silicon, or
  `/usr/local/etc/nginx/certs/...` on Intel.
- **Windows**: `C:/nginx/certs/...`, written with forward slashes.

```nginx
# Send "Connection: upgrade" only when the client asked for a WebSocket upgrade.
map $http_upgrade $connection_upgrade {
    default upgrade;
    ''      close;
}

# HTTP -> HTTPS
server {
    listen 80;
    server_name .sharpnr.test;
    return 301 https://$host$request_uri;
}

# API: this engine
server {
    listen 443 ssl;
    server_name api.sharpnr.test;

    ssl_certificate     /etc/nginx/certs/_wildcard.sharpnr.test.pem;
    ssl_certificate_key /etc/nginx/certs/_wildcard.sharpnr.test-key.pem;

    location / {
        # 127.0.0.1, not "localhost": the engine only trusts X-Forwarded-For
        # from 127.0.0.1 (main.go), and "localhost" may resolve to ::1.
        proxy_pass http://127.0.0.1:8080;
        proxy_http_version 1.1;

        # WebSocket (/api/v1/ws)
        proxy_set_header Upgrade $http_upgrade;
        proxy_set_header Connection $connection_upgrade;

        proxy_set_header Host $host;
        proxy_set_header X-Real-IP $remote_addr;
        proxy_set_header X-Forwarded-For $proxy_add_x_forwarded_for;
        proxy_set_header X-Forwarded-Proto https;
    }

    # MCP can stream its responses, so pass them through without buffering.
    location = /mcp {
        proxy_pass http://127.0.0.1:8080;
        proxy_http_version 1.1;
        proxy_buffering off;

        proxy_set_header Host $host;
        proxy_set_header X-Real-IP $remote_addr;
        proxy_set_header X-Forwarded-For $proxy_add_x_forwarded_for;
        proxy_set_header X-Forwarded-Proto https;
    }
}

# One block per web app: copy it and change server_name and the port.
server {
    listen 443 ssl;
    server_name hr.sharpnr.test;

    ssl_certificate     /etc/nginx/certs/_wildcard.sharpnr.test.pem;
    ssl_certificate_key /etc/nginx/certs/_wildcard.sharpnr.test-key.pem;

    location / {
        proxy_pass http://127.0.0.1:6966;
        proxy_http_version 1.1;

        # Dev servers use WebSockets for hot reload
        proxy_set_header Upgrade $http_upgrade;
        proxy_set_header Connection $connection_upgrade;

        proxy_set_header Host $host;
        proxy_set_header X-Real-IP $remote_addr;
        proxy_set_header X-Forwarded-For $proxy_add_x_forwarded_for;
        proxy_set_header X-Forwarded-Proto https;
    }
}
```

Ports the web apps use locally:

| Host                           | Port | Host                         | Port |
| ------------------------------ | ---- | ---------------------------- | ---- |
| `api.sharpnr.test` (engine)    | 8080 | `cables.sharpnr.test`        | 6962 |
| `docs.sharpnr.test`            | 6954 | `accounting.sharpnr.test`    | 6963 |
| `administration.sharpnr.test`  | 6955 | `auth.sharpnr.test`          | 6964 |
| `stockwave.sharpnr.test`       | 6956 | `hospitality.sharpnr.test`   | 6965 |
| `cortex.sharpnr.test`          | 6957 | `hr.sharpnr.test`            | 6966 |
| `sharpnr.test`                 | 6958 | `iam.sharpnr.test`           | 6967 |
| `marketplace.sharpnr.test`     | 6959 | `sharpcrm.sharpnr.test`      | 6968 |
| `silo.sharpnr.test`            | 6960 | `orchestrator.sharpnr.test`  | 6969 |
| `folio.sharpnr.test`           | 6961 | `healthcare.sharpnr.test`    | 6970 |

Test the config, then start or reload nginx:

| OS      | Command                                                                                     |
| ------- | ------------------------------------------------------------------------------------------- |
| Linux   | `sudo nginx -t && sudo systemctl reload nginx`                                              |
| macOS   | `sudo nginx -t && sudo brew services restart nginx` (root is needed to listen on port 443)  |
| Windows | In `C:\nginx`: `.\nginx.exe -t`, then `start nginx` the first time, or `.\nginx.exe -s reload` after changes. Stop it with `.\nginx.exe -s quit`. |

- If `nginx -t` reports a duplicate `connection_upgrade` variable, your main
  config already defines that map. Delete the `map` block from `sharpnr.conf`.
- On Windows, if nginx won't start, read `C:\nginx\logs\error.log`. Another
  program may already use port 80 or 443; check with `netstat -ano | findstr ":443"`.

### Adding a new web app

A new app at `https://<name>.sharpnr.test` needs three things:

1. A hosts file line (step 5).
2. A `server` block in `sharpnr.conf` for its port.
3. Its origin in the development list in [config/cors.go](../config/cors.go).
   Without that, the browser blocks its calls to the API.

---

## 8. Configure the engine

```bash
cp .env.example .env.development
```

In PowerShell: `Copy-Item .env.example .env.development`

The engine picks the file from the `APP_ENV` environment variable of the
process. It defaults to `development`, which loads `.env.development`.
Setting `APP_ENV` inside the file doesn't change which file is loaded.

Edit `.env.development`:

| Variable                         | Set to                                  | Notes                                                       |
| -------------------------------- | --------------------------------------- | ----------------------------------------------------------- |
| `DB_USER`                        | `sharpnr`                               | from step 3                                                 |
| `DB_PASSWORD`                    | `sharpnr_dev`                           | required; the engine won't start if it's empty              |
| `JWT_SECRET`                     | a random string of at least 32 bytes    | generate one with `openssl rand -base64 48` (on Windows, in Git Bash) |
| `SMTP_USERNAME`, `SMTP_PASSWORD` | real credentials, or any placeholder    | required to start, but only used when an email is sent      |

Everything else can stay as it is. Never commit this file; `.gitignore`
already excludes it.

The file has a few rules:

- Put `#` comments on their own line, never after a value. The Makefile
  includes this file, and make keeps the spaces before a `#` as part of the
  value, which breaks `make run` and `make migrate-*`.
- Durations need a unit: `15m`, `24h`, `168h`.
- `JWT_ACCESS_TTL` must be shorter than `JWT_REFRESH_TTL`.

### Email (optional)

The engine starts without working SMTP. Emails then fail with a `dial error`
line in the log, and nothing else breaks. To send real mail, for example
through Gmail:

1. Turn on 2-Step Verification for the Google account, then create an app
   password at https://myaccount.google.com/apppasswords.
2. Set `SMTP_HOST=smtp.gmail.com`, `SMTP_PORT=465`, `SMTP_USERNAME=<you>@gmail.com`
   and `SMTP_PASSWORD=<the app password>`.

Port 465 (or `SMTP_ENCRYPTION=ssl`) uses implicit TLS, and any other port
uses STARTTLS. The engine has no plain, unencrypted SMTP mode, so a local
mail catcher only works if you set it up with TLS. Gmail sends from your own
address unless the `EMAIL_FROM_*` addresses are verified aliases on that
account.

You can sign up without email at all; see [step 10](#sign-up-an-organization-without-email).

---

## 9. Run the engine

```bash
make run        # same as: go run .
```

In PowerShell: `go run .`

At startup the engine loads its config, connects to Redis and PostgreSQL,
applies any pending migrations, and starts listening on `PORT`. The first run
applies every migration, which takes about 15 seconds. A healthy start logs:

```
✅ Redis connected successfully.
✅ PostgreSQL connected successfully.
✅ Database migration completed.
🚀 SERO Event Relay started.
🧹 Expired mobile session sweeper started.
App started on :8080 ...
```

In development the engine also prints every route at startup; that's normal.

For hot reload, run `make watch` (needs `air`). Air builds into a `tmp/`
folder in the repo; don't commit it.

---

## 10. Check that it works

```bash
curl http://localhost:8080/health          # the engine directly
curl https://api.sharpnr.test/health       # through nginx (Windows: curl.exe)
```

Both should return `{"status":"ok",...}`. `/version` also shows the commit and
build time.

In a browser, open https://api.sharpnr.test/swagger/index.html. The page
should load with no certificate warning.

### Sign up an organization without email

The signup OTP is stored in Redis for `SIGNUP_STAGING_TTL`. After you start
a signup, read it:

```bash
redis-cli GET org:signup:staging:email:you@example.com   # prints the signup ID
redis-cli GET org:signup:staging:<signup-id>             # JSON; the code is in "Otp"
```

Write the email in lowercase. On Arch use `valkey-cli`. With Docker, prefix
the commands with `docker exec sharpnr-redis`.

---

## 11. Migrations

The engine applies pending migrations on every start
([shared/database/migrate.go](../shared/database/migrate.go)). A `git pull`
followed by `make run` keeps your database up to date.

You use the CLI to create migrations and to fix problems. The `make` targets
read the database settings from `.env.development`. Add `ENV=production` to
use `.env.production` instead, and be careful when you do.

| Command                                     | What it does                                                                                  |
| ------------------------------------------- | --------------------------------------------------------------------------------------------- |
| `make migrate-create name=add_cost_center`  | creates the next numbered pair, `NNNNNN_add_cost_center.up.sql` and `.down.sql`, in `migrations/` |
| `make migrate-up`                           | applies all pending migrations                                                                |
| `make migrate-down`                         | rolls back the last migration                                                                 |
| `make migrate-down-all`                     | rolls back everything, which deletes all tables and data                                      |
| `make migrate-version`                      | shows the current version, and whether it's dirty                                             |
| `make migrate-goto v=N`                     | migrates up or down to version N                                                              |
| `make migrate-force v=N`                    | sets the version without running anything (used to fix a dirty state)                         |

Always create migration files with `make migrate-create`. Never write or
renumber them by hand. Fill in both the `up` and the `down` file.

### Fixing a dirty database

If a migration fails, golang-migrate marks the database as dirty and the
engine refuses to start with `Dirty database version N. Fix and force version.`
To recover:

1. Fix the SQL in migration N.
2. Make sure the failed run left nothing behind. PostgreSQL runs each
   migration file as a single transaction, so usually nothing is left.
3. Run `make migrate-force v=<N-1>`, then start the engine again (or run
   `make migrate-up`).

### Without make (PowerShell)

```powershell
$DB = "postgres://sharpnr:sharpnr_dev@localhost:5432/sharpnrdb?sslmode=disable"
migrate -path migrations -database $DB version
migrate -path migrations -database $DB up
migrate create -ext sql -dir migrations -seq add_cost_center
```

### Starting over

Run `make migrate-down-all`, then `make run`. You can also drop and recreate
the database (step 3).

---

## 12. Tests, lint and Swagger

```bash
make test      # go test ./... -v
make lint      # needs golangci-lint
swag init      # regenerates docs/ after you change Swagger annotations
```

The Sentinel repository tests run against a real database and are skipped
unless `SENTINEL_TEST_DSN` is set. Use a separate, migrated database so test
rows don't end up in your development data:

```sql
-- as an admin user (step 3)
CREATE DATABASE sharpnrdb_test OWNER sharpnr;
```

```bash
TEST_DB="postgres://sharpnr:sharpnr_dev@localhost:5432/sharpnrdb_test?sslmode=disable"
migrate -path migrations -database "$TEST_DB" up
SENTINEL_TEST_DSN="$TEST_DB" go test ./sentinel/...
```

---

## 13. Troubleshooting

| You see                                                              | Cause and fix                                                                                                               |
| -------------------------------------------------------------------- | --------------------------------------------------------------------------------------------------------------------------- |
| `could not load .env.development — falling back to process environment` | You're not in the repository root, or the file doesn't exist (step 8).                                                   |
| `missing required environment variable: X`                           | `X` is empty or missing in `.env.development`.                                                                              |
| `missing required config value: DB_PASSWORD`                         | Set a database password (steps 3 and 8).                                                                                    |
| `JWT_SECRET is too short`                                            | Use at least 32 bytes: `openssl rand -base64 48`.                                                                           |
| `invalid duration for X`                                             | Add a unit (`168h`, not `168`). Also check for an inline `#` comment after the value.                                       |
| `JWT_ACCESS_TTL (...) must be shorter than JWT_REFRESH_TTL (...)`     | Lower the access TTL or raise the refresh TTL.                                                                              |
| `Failed to connect to Redis at 127.0.0.1:6379`                       | Redis isn't running (step 4). On Windows, the Ubuntu (WSL) window may be closed.                                            |
| `Failed to connect to DB`                                            | PostgreSQL isn't running, or `DB_USER`, `DB_PASSWORD` or `DB_NAME` is wrong. Try the `psql` check in step 3.                |
| `Dirty database version N. Fix and force version.`                   | A migration failed; see [Fixing a dirty database](#fixing-a-dirty-database).                                                |
| `unknown driver postgres (forgotten import?)` from `migrate`         | The CLI was built without `-tags postgres`. Reinstall it ([Go tools](#go-tools-every-os)).                                  |
| `pq: unsupported sslmode "disable   "` from `make migrate-*`          | There's an inline comment after a value in `.env.development`; move it to its own line.                                     |
| `[worker N] dial error: ...` in the log                              | SMTP isn't set up. This is harmless unless you need email (step 8).                                                         |
| Browser: `NET::ERR_CERT_AUTHORITY_INVALID` or a certificate warning   | Run `mkcert -install`, then restart the browser. Firefox needs the extra steps in step 6.                                  |
| Browser: the site can't be reached                                   | The name is missing from the hosts file (step 5). On Windows, also run `ipconfig /flushdns`.                                |
| nginx: `502 Bad Gateway`                                             | The engine (or that web app) isn't running on its port.                                                                     |
| You log in, but the next request returns `401`                        | You're using `localhost` or plain HTTP. Open the app at `https://<app>.sharpnr.test` instead.                               |
| CORS error in the browser console                                    | The app's origin isn't in the development list in [config/cors.go](../config/cors.go).                                      |
