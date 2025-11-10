# Mailpitのインストール

## インストール

```
[tambara@reactivo3 ~]$ sudo sh < <(curl -sL https://raw.githubusercontent.com/axllent/mailpit/develop/install.sh)
Installed successfully to "/usr/local/bin/mailpit".
```

## ヘルプ

```
[tambara@reactivo3 ~]$ sudo /usr/local/bin/mailpit -h
Mailpit is an email testing tool for developers.

It acts as an SMTP server, and provides a web interface to view all captured emails.

Documentation:
  https://github.com/axllent/mailpit
  https://mailpit.axllent.org/docs/

Usage:
  mailpit [flags]
  mailpit [command]

Available Commands:
  dump        Dump all messages from a database to a directory
  ingest      Ingest a file or folder of emails for testing
  readyz      Run a healthcheck to test if Mailpit is running
  reindex     Reindex the database
  sendmail    A sendmail command replacement for Mailpit
  version     Display the current version & update information

Flags:
  -d, --database string                   Database to store persistent data
      --disable-wal                       Disable WAL for local database (allows NFS mounted DBs)
      --disable-version-check             Disable version update checking
      --compression int                   Compression level to store raw messages (0-3) (default 1)
      --label string                      Optional label identify this Mailpit instance
      --tenant-id string                  Database tenant ID to isolate data
  -m, --max int                           Max number of messages to store (default 500)
      --max-age string                    Max age of messages in either (h)ours or (d)ays (eg: 3d)
      --use-message-dates                 Use message dates as the received dates
      --ignore-duplicate-ids              Ignore duplicate messages (by Message-ID)
      --log-file string                   Log output to file instead of stdout
  -q, --quiet                             Quiet logging (errors only)
  -v, --verbose                           Verbose logging
  -l, --listen string                     HTTP bind interface & port for UI (default "[::]:8025")
      --webroot string                    Set the webroot for web UI & API (default "/")
      --ui-auth-file string               A password file for web UI & API authentication
      --ui-tls-cert string                TLS certificate for web UI (HTTPS) - requires ui-tls-key
      --ui-tls-key string                 TLS key for web UI (HTTPS) - requires ui-tls-cert
      --api-cors string                   Set API CORS Access-Control-Allow-Origin header
      --block-remote-css-and-fonts        Block access to remote CSS & fonts
      --enable-spamassassin string        Enable integration with SpamAssassin
      --allow-untrusted-tls               Do not verify HTTPS certificates (link checker & screenshots)
      --disable-http-compression          Disable HTTP compression support (web UI & API)
      --hide-delete-all-button            Hide the "Delete all" button in the web UI
      --send-api-auth-file string         A password file for Send API authentication
      --send-api-auth-accept-any          Accept any username and password for the Send API endpoint, including none
  -s, --smtp string                       SMTP bind interface and port (default "[::]:1025")
      --smtp-auth-file string             A password file for SMTP authentication
      --smtp-auth-accept-any              Accept any SMTP username and password, including none
      --smtp-tls-cert string              TLS certificate for SMTP (STARTTLS) - requires smtp-tls-key
      --smtp-tls-key string               TLS key for SMTP (STARTTLS) - requires smtp-tls-cert
      --smtp-require-starttls             Require SMTP client use STARTTLS
      --smtp-require-tls                  Require client use SSL/TLS
      --smtp-auth-allow-insecure          Allow insecure PLAIN & LOGIN SMTP authentication
      --smtp-strict-rfc-headers           Return SMTP error if message headers contain <CR><CR><LF>
      --smtp-max-recipients int           Maximum SMTP recipients allowed (default 100)
      --smtp-allowed-recipients string    Only allow SMTP recipients matching a regular expression (default allow all)
      --smtp-ignore-rejected-recipients   Ignore rejected SMTP recipients with 2xx response
      --smtp-disable-rdns                 Disable SMTP reverse DNS lookups
      --smtp-relay-config string          SMTP relay configuration file to allow releasing messages
      --smtp-relay-all                    Auto-relay all new messages via external SMTP server (caution!)
      --smtp-relay-matching string        Auto-relay new messages to only matching recipients (regular expression)
      --smtp-forward-config string        SMTP forwarding configuration file for all messages
      --enable-chaos                      Enable Chaos functionality (API / web UI)
      --chaos-triggers string             Enable Chaos & set the triggers for SMTP server
      --pop3 string                       POP3 server bind interface and port (default "[::]:1110")
      --pop3-auth-file string             A password file for POP3 server authentication (enables POP3 server)
      --pop3-tls-cert string              Optional TLS certificate for POP3 server - requires pop3-tls-key
      --pop3-tls-key string               Optional TLS key for POP3 server - requires pop3-tls-cert
  -t, --tag string                        Tag new messages matching filters
      --tags-config string                Load tags filters from yaml configuration file
      --tags-title-case                   TitleCase new tags generated from plus-addresses and X-Tags
      --tags-disable string               Disable auto-tagging, comma separated (eg: plus-addresses,x-tags)
      --tags-username                     Auto-tag messages with the authenticated username
      --enable-prometheus string          Enable Prometheus metrics: true|false|<ip:port> (eg:'0.0.0.0:9090')
      --webhook-url string                Send a webhook request for new messages
      --webhook-limit int                 Limit webhook requests per second (default 1)

Use "mailpit [command] --help" for more information about a command.
```

## Mailpitの起動確認

```
$ /usr/local/bin/mailpit --webroot mail --max 0 --database mailpit.db
```

## RedmineのSMTP設定

/var/lib/redmine-6.1/config/configuration.yml
`production:`の部分に以下を追加

```
production:
  email_delivery:
    delivery_method: :smtp
    smtp_settings:
      address: "localhost"
      port: 1025
```

## Redmineの再起動

```
[tambara@reactivo3 config]$ sudo systemctl restart redmine.service
[sudo] password for tambara: 
[tambara@reactivo3 config]$ sudo systemctl status redmine.service
● redmine.service - Redmine
     Loaded: loaded (/etc/systemd/system/redmine.service; enabled; preset: disabled)
     Active: active (running) since Mon 2025-11-10 08:56:53 UTC; 10s ago
   Main PID: 7031 (bundle)
      Tasks: 7 (limit: 48641)
     Memory: 165.3M
        CPU: 5.505s
     CGroup: /system.slice/redmine.service
             └─7031 "puma 7.0.4 (tcp://0.0.0.0:3000) [redmine-6.1]"

Nov 10 08:56:53 reactivo3 systemd[1]: Started Redmine.
Nov 10 08:56:54 reactivo3 bash[7031]: Puma starting in single mode...
Nov 10 08:56:54 reactivo3 bash[7031]: * Puma version: 7.0.4 ("Romantic Warrior")
Nov 10 08:56:54 reactivo3 bash[7031]: * Ruby version: ruby 3.3.8 (2025-04-09 revision b200bad6cd) [x86_64-linux]
Nov 10 08:56:54 reactivo3 bash[7031]: *  Min threads: 0
Nov 10 08:56:54 reactivo3 bash[7031]: *  Max threads: 5
Nov 10 08:56:54 reactivo3 bash[7031]: *  Environment: production
Nov 10 08:56:54 reactivo3 bash[7031]: *          PID: 7031
Nov 10 08:56:59 reactivo3 bash[7031]: * Listening on http://0.0.0.0:3000
Nov 10 08:56:59 reactivo3 bash[7031]: Use Ctrl-C to stop
```

## Systemdに登録

userを追加

```
sudo adduser mailpit
```

/etc/systemd/systemにmailpit.serviceという名前で以下の内容のファイルを追加

```
[Unit]
Description=Mailpit
After=network.target

[Service]
Type=simple
User=mailpit
Group=mailpit
WorkingDirectory=/home/mailpit
Environment=MP_DATABASE=/home/mailpit/mailpit.db
Environment=MP_MAX_MESSAGES=0
Environment=MP_WEBROOT=mail
ExecStart=/usr/local/bin/mailpit
Restart=always
RestartSec=10

[Install]
WantedBy=multi-user.target
```


