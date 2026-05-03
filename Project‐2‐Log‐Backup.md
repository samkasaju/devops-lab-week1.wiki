Click New page, title: Project-2-Log-Backup
# Project 2 - Log Backup

## Goal
Write a backup script to compress and rotate logs daily using cron.

## Script: log-backup.sh

### Parameters
| Parameter | Default | Description |
|-----------|---------|-------------|
| $1 | /var/log | Source log directory |
| $2 | /var/backups/logs | Backup destination |
| $3 | 7 | Days to keep backups |

### What it does
1. Creates backup directory if missing
2. Compresses logs into .tar.gz with timestamp
3. Deletes backups older than KEEP_DAYS

## Cron Schedule
Runs daily at 2am:
0 2 * * * /vagrant/scripts/log-backup.sh

## Logs Location
Backups stored in: `/var/backups/logs/`
Format: `logs_YYYY-MM-DD_HH-MM-SS.tar.gz`

## How to Test Manually
sudo /vagrant/scripts/log-backup.sh
ls -lh /var/backups/logs/