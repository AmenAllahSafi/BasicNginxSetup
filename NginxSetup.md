# Nginx Setup

**Note:** While server block paths differ between Debian and RHEL systems, installing and managing Nginx via `systemd` is nearly identical across both distributions.

---

## Installation

First, update your package index and install **Nginx**.

On **Ubuntu 26.10** (`apt`):

```bash
sudo apt update && sudo apt install nginx -y
```

On **Rocky Linux 10.3** (`dnf`):

```bash
sudo dnf install nginx -y
```

---

## Enabling & Starting Nginx

Ubuntu starts Nginx automatically after installation, while Rocky Linux leaves it stopped. Run the following command on **both** distributions to start Nginx immediately and enable it on boot:

```bash
sudo systemctl enable --now nginx
```

Verify that Nginx is active and running:

```bash
sudo systemctl status nginx
```

*(**Rocky Linux Note:** If your firewall is active, allow HTTP traffic so you can reach your web server:)*

```bash
sudo firewall-cmd --permanent --add-service=httpsudo firewall-cmd --reload
```

---

## Setting Up Server Blocks

Creating the web root directory and test page works the same way on both **Ubuntu** and **Rocky Linux**.

Create the root directory for your domain:

```bashb
sudo mkdir -p /var/www/yourpage.com
```

Set the proper directory permissions:

```bash
sudo chmod -R 755 /var/www/yourpage.com
```

Create a sample `index.html` file to test the configuration later:

```bash
sudo tee /var/www/yourpage.com/index.html > /dev/null <<EOF<!DOCTYPE html><html lang="en"><head>    <meta charset="UTF-8">    <meta name="viewport" content="width=device-width, initial-scale=1.0">    <title>Welcome to yourpage.com</title>    <style>        body {            font-family: system-ui, -apple-system, sans-serif;            display: flex;            justify-content: center;            align-items: center;            height: 100vh;            margin: 0;            background-color: #f4f4f9;            color: #333;        }        .card {            background: white;            padding: 2rem 3rem;            border-radius: 8px;            box-shadow: 0 4px 6px rgba(0, 0, 0, 0.1);            text-align: center;        }    </style></head><body>    <div class="card">        <h1>Congrats, looks like the tutorial worked!</h1>        <p>Your Nginx server block for <strong>yourpage.com</strong> is live.</p>    </div></body></html>EOF
```

*(**Rocky Linux Note:** Apply the proper SELinux context so Nginx has permission to serve files from this directory:)*

```bashb
sudo chcon -Rt httpd_sys_content_t /var/www/yourpage.com
```

---

## Configuring the Server Block

This is where Debian-based and RHEL-based distributions handle configurations differently:

- **Ubuntu** uses `sites-available/` to store configurations and symlinks them to `sites-enabled/` to activate them.
- **Rocky Linux** loads any `.conf` file placed directly inside `/etc/nginx/conf.d/`.

**On Ubuntu:**

Create a new server block configuration file inside `sites-available`:

```bash
sudo tee /etc/nginx/sites-available/yourpage.com > /dev/null <<EOF
server {
    listen 80;
    listen [::]:80;

    root /var/www/yourpage.com;
    index index.html index.htm;

    server_name yourpage.com www.yourpage.com;

    location / {
        try_files \$uri \$uri/ =404;
    }
}
EOF
```

Create a symbolic link to `sites-enabled`:

```bash
sudo ln -s /etc/nginx/sites-available/yourpage.com /etc/nginx/sites-enabled/
```

*(Optional)* Unlink the default configuration file to prevent conflicts:

```bash
sudo unlink /etc/nginx/sites-enabled/default
```

**On Rocky Linux:**

Create a `.conf` file directly inside `/etc/nginx/conf.d/`:

```bash
sudo tee /etc/nginx/conf.d/yourpage.com.conf > /dev/null <<EOF
server {
    listen 80;
    listen [::]:80;

    root /var/www/yourpage.com;
    index index.html index.htm;

    server_name yourpage.com www.yourpage.com;

    location / {
        try_files \$uri \$uri/ =404;
    }
}
EOF

```

---

## Testing & Reloading Nginx

Before applying your changes, test the Nginx configuration syntax for errors (run on **both** distributions):

```bash
sudo nginx -t
```

If the test reports `syntax is ok` and `test is successful`, reload Nginx to apply the new server block:

```bash
sudo systemctl reload nginx.service
```

---

## Verifying Your Setup

Because `yourpage.com` is a local test domain, map it to your server's IP address in your local machine's `/etc/hosts` file (or use `127.0.0.1` if testing locally on the server):

```bash
echo "127.0.0.1 yourpage.com www.yourpage.com" | sudo tee -a /etc/hosts
```

Finally, test it with `curl` or open `http://yourpage.com` in your browser:

```bash
curl http://yourpage.com
```


