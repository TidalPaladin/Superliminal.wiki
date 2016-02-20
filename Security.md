# Security
Generally, Superliminal can be configured with proper ownership and permission settings using the following commands
```
sudo chmod 750 /var/www/html
cd /var/www/html/server_files
sudo chmod 770 accounts.json settings.ini

## File permissions/ownership
The majority of Superliminal's files should be owned by `USER:www-data` and given permissions `750`.  Some files require write permissions for the group `www-data` and are as follows
```
/server_files/accounts.json
/server_files/settings.ini
```
