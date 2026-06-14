# Website Guardian

**Production-Ready Website & Database Monitoring + Auto Backup System**

A standalone, secure, and lightweight monitoring tool designed for PHP/MySQL websites on **shared cPanel hosting**.

---

## Features

* Real-time file change detection (New / Modified / Deleted)
* Database change detection using secure hash
* Automatic full backup (Files + Database + Change Report)
* Telegram notifications with backup attachment (when under 50MB)
* Baseline learning mode (no false alerts on first run)
* Deployment Mode (suppress alerts during updates)
* Smart exclusions and cleanup
* Snapshot retention management
* Emergency & Large change detection
* Fully isolated — works safely on shared hosting

---

## Folder Structure

website-guardian/
├── config/config.php              # ← Main configuration
├── monitor.php                    # Main monitoring script
├── reset_baseline.php             # Reset baseline after major updates
├── src/
│   ├── FileMonitor.php
│   ├── DatabaseMonitor.php
│   ├── BackupManager.php
│   ├── TelegramNotifier.php
│   ├── SnapshotManager.php
│   ├── Logger.php
│   └── Utils.php
├── storage/
│   ├── backups/
│   ├── snapshots/
│   ├── reports/
│   └── logs/
└── README.md


---

## Installation Guide

### Step 1: Upload Files

1. Upload the entire `website-guardian` folder into your website's root directory.
2. Example path:  
   `/home/username/public_html/yourdomain.com/website-guardian/`

### Step 2: Set Permissions

Run these commands in Terminal:

```bash
chmod -R 755 website-guardian
chmod -R 700 website-guardian/storage

Step 3: Configure the SystemEdit the config file:

nano config/config.php

Key settings to change:

'website_name'       => 'google.com',
'website_root'       => __DIR__ . '/../..',        // Usually correct

// Database
'db_host'            => 'localhost',
'db_name'            => 'your_db_name',
'db_user'            => 'your_db_user',
'db_pass'            => 'your_password',

// Telegram
'telegram_bot_token' => 'YOUR_BOT_TOKEN_HERE',
'telegram_chat_id'   => 'YOUR_CHAT_ID_HERE',

'deployment_mode'    => false,   // Set to true during major updates

'website_name'       => 'fashglobaltech.com.ng',
'website_root'       => __DIR__ . '/../..',        // Usually correct

// Database
'db_host'            => 'localhost',
'db_name'            => 'your_db_name',
'db_user'            => 'your_db_user',
'db_pass'            => 'your_password',

// Telegram
'telegram_bot_token' => 'YOUR_BOT_TOKEN_HERE',
'telegram_chat_id'   => 'YOUR_CHAT_ID_HERE',

'deployment_mode'    => false,   // Set to true during major updates

pwd
which php

Example Output:pwd → /home/avotoxch/public_html/google.com/website-guardian
which php → /usr/local/bin/php

Recommended Cron Command (Every 30 Minutes)

Go to cPanel → Cron Jobs and add this:

/usr/local/bin/php -f /home/YOUR_USERNAME/public_html/YOUR_DOMAIN/website-guardian/monitor.php >> /home/YOUR_USERNAME/public_html/YOUR_DOMAIN/website-guardian/storage/logs/cron-debug.log 2>&1

How to Customize for Any Account:

Replace these parts: YOUR_USERNAME → Your cPanel username (e.g. axotoxch)
YOUR_DOMAIN → Your domain folder (e.g. google.com or public_html)

Full Example for another domain:

/usr/local/bin/php -f /home/johnsmith/public_html/example.com/website-guardian/monitor.php >> /home/johnsmith/public_html/example.com/website-guardian/storage/logs/cron-debug.log 2>&1

Recommended Schedules

Frequency            Cron Expression        Use Case
Every 15 minutes      */15 * * * *          Recommended
Every 30 minutes      */30 * * * *          Balanced
Every 1 hour          0 * * * *             Low traffic sites



First Run & TestingRun this command manually first:

cd ~/public_html/yourdomain.com/website-guardian
/usr/local/bin/php monitor.php

You should receive a Telegram message saying "Baseline snapshot established".



Security

All sensitive files are protected via .htaccess

Only runs via CLI / Cron

Credentials stored only in config/config.php

Never commit config file to Git


Website Guardian is now protecting your website.Developed for: Shared cPanel Hosting

Status: Production Ready




