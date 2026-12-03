# What I practised: development to deployment

## My learning sequence

1. Built REST API exercises with FastAPI, Dockerized them, and used GitHub Actions to build/push images and deploy to AWS EC2.
2. Learned Django project/app commands and the framework's models, views, templates, and database support. Practised deployment to ECS using Docker and Actions.
3. Used backup files to restore an existing app/database on a new EC2 instance, then checked that old data appeared.

FastAPI can also use databases; Django is not the only framework with that capability.

## The workflow I want to remember

**Code → run locally → package → test containers → build/push in CI → deploy → verify → maintain backups.**

| Step | What I do | Why |
| --- | --- | --- |
| Get code | Pull the agreed Git revision and read setup instructions. | Know exactly what is being deployed. |
| Run locally | Install dependencies and use the project's command, such as `npm start` or `python manage.py runserver`. | Separate app/setup failures from container failures. |
| Containerize | Write Dockerfiles; install dependencies such as those in `requirements.txt`. Use Compose for related services when useful. | Reproduce the runtime setup. |
| Automate | Add YAML under `.github/workflows/` with intended push/PR triggers and build/test/push steps. | Reduce repeated manual work. |
| Deploy | Pull/run the image on EC2 or update the target service. | Release the chosen version. |
| Verify | Check logs, service health, public IP/domain, and actual endpoints. | A green workflow does not prove the app works. |
| Restore | Copy the required backups/configuration and validate recovered records. | Confirm recovery rather than just importing a file. |

Developers own app logic; I investigate Docker, pipeline, infrastructure, and deployment issues in my scope. Some failures need joint investigation.

## Nemani restoration exercise

**Memory cue:** database first, app files/configuration next, web server routes requests to the app.

1. On EC2, install the required PHP, Nginx, and SQL services.
2. Create the database and a suitably permitted user; import the SQL backup.
3. Copy app files, for example with `scp`, and place them under the intended `/var/www/` app directory.
4. Update the actual project's database configuration. The original note named `/var/www/sites/default/settings.py`; verify that path because a PHP app may use a different config file.
5. Configure Nginx and appropriate file ownership/permissions.
6. Check Nginx syntax, enable the site, and verify the restored app/data.

SSH runs commands on EC2; `scp` copies files between machines. `home/ubuntu` and `/var/www/` are different directories.

Example Nginx site file, `/etc/nginx/sites-available/myapp`:

```nginx
server {
    listen 80;
    server_name myapp.local;
    root /var/www/myapp;
    index index.php index.html;

    location / {
        try_files $uri $uri/ /index.php?$args;
    }
    location ~ \.php$ {
        include snippets/fastcgi-php.conf;
        fastcgi_pass unix:/run/php/php8.1-fpm.sock;
    }
    location ~ /\.ht {
        deny all;
    }
}
```

Match the domain, root, and PHP-FPM socket to the installed project. `php8.1` is the historical example, not a version recommendation.

```sh
sudo nano /etc/nginx/sites-available/myapp
sudo ln -s /etc/nginx/sites-available/myapp /etc/nginx/sites-enabled/
sudo nginx -t
sudo systemctl restart nginx
```

Create the symlink only if needed. Restart after the syntax check succeeds.

[Bash notes](bash_script.md) · [Contents](index.md)
