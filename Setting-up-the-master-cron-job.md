WebEngine CMS utilizes cron jobs (scheduled tasks) to keep your website information updated. To set-up the master cron job please follow the instructions below.

## Add the master cron job to cPanel

1. Log-in to your cPanel account
2. Navigate to Advanced -> Cron Jobs
3. Scroll down to "Add New Cron Job"
4. Select the common setting "Once Per Minute"
5. Add WebEngine's master cron path inside the "Command" field:
`/usr/bin/php -q /home/PATH_TO_YOUR_WEBENGINE_FILES/includes/cron/cron.php >/dev/null`

Note: Make sure you edit _PATH_TO_YOUR_WEBENGINE_FILES_ with the path to your website files.