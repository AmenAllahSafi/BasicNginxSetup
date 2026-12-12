# Practice Lab: Do It Yourself (Vagrant Setup)

Want to practice the **Nginx Setup Guide** in a safe, isolated environment without touching your main operating system? You can use **Vagrant** to spin up disposable virtual machines for both **Ubuntu** and **Rocky Linux** in minutes.

---

## Prerequisites

Before starting, make sure you have the following installed on your machine:

1. **A Hypervisor:** [VirtualBox](https://www.google.com/goto?url=CAESUwHEIkXX-O5cfzwY2E5l6xDUL5TFsky3qzocmYvPXs_6euvNiUofLzZbKl4DZg-ZTZDxI8HU6iu-NXMja7uouYUgi6ewxwTXNBFgc6AW_Ycm-a3g) (recommended for beginners) or `libvirt/KVM`.
2. **Vagrant:** Download and install it from the [HashiCorp Vagrant Downloads](https://www.google.com/goto?url=CAESZwHEIkXXU1VsyBQwN8vfAo61AXPTNPQ9C_a-2Y5xjvqlQxhbaY7Q-WFsPTXIIF1FKcFZkLTVHDKL19ANi3g4NbqSmIY-xHHqMtpJbFJpKdhM09t3K2AFZR-AbAkBweZhH8Q5pVVWYIk) page.

---

## Step 1: Create Your Lab Folders

Because Vagrant looks for a file named `Vagrantfile` inside the current directory, create two separate folders one for each distribution:

```bash
mkdir -p ~/nginx-lab/ubuntu ~/nginx-lab/rocky
```

---

## Step 2: Create the `Vagrantfile` Configurations

1. Ubuntu `Vagrantfile`

Create the `Vagrantfile` inside `~/nginx-lab/ubuntu/`:

```bash
cat <<EOF > ~/nginx-lab/ubuntu/VagrantfileVagrant.configure("2") do |config|  # Community-maintained Ubuntu 26.04 LTS base box (closest LTS to 26.10)  config.vm.box = "cloud-image/ubuntu-26.04"  config.vm.hostname = "ubuntu-nginx"  # Forward guest port 80 (Nginx) to host port 8081  config.vm.network "forwarded_port", guest: 80, host: 8081  config.vm.provider "virtualbox" do |vb|    vb.memory = "1024"    vb.cpus = 1  endendEOF
```

2. Rocky Linux `Vagrantfile`

Create the `Vagrantfile` inside `~/nginx-lab/rocky/`:

```bash
cat <<EOF > ~/nginx-lab/rocky/VagrantfileVagrant.configure("2") do |config|  # Official Rocky Linux 10 base box  config.vm.box = "rockylinux/10"  config.vm.hostname = "rocky-nginx"  # Forward guest port 80 (Nginx) to host port 8082  config.vm.network "forwarded_port", guest: 80, host: 8082  # Disable default synced folder to prevent VirtualBox Guest Additions errors  config.vm.synced_folder ".", "/vagrant", disabled: true  config.vm.provider "virtualbox" do |vb|    vb.memory = "1024"    vb.cpus = 1  endendEOF
```

---

## Step 3: Start & Connect to the Virtual Machines

### Practicing on Ubuntu

1. Navigate to the Ubuntu lab folder and boot the VM:

```bash
cd ~/nginx-lab/ubuntu && vagrant up
```

2. Connect via SSH:

```bash
vagrant ssh
```

3. Follow the steps in **`NginxSetup.md`** for **Ubuntu**.

### Practicing on Rocky Linux

1. Open a new terminal tab, navigate to the Rocky lab folder, and boot the VM:

```bash
cd ~/nginx-lab/rocky && vagrant up
```

2. Connect via SSH:

```bash
vagrant ssh
```

3. Follow the steps in **`NginxSetup.md`** for **Rocky Linux**.

---

## Step 4: Testing in Your Host Browser

Because both `Vagrantfile` setups include **port forwarding**, you can test your `yourpage.com` server block directly from your main computer's browser:

1. Add the following line to your **host machine's** `/etc/hosts` file (on Windows: `C:\Windows\System32\drivers\etc\hosts`):

```textile
127.0.0.1 yourpage.com www.yourpage.com
```

2. Visit your servers in your browser:
   - **Ubuntu Nginx:** `http://yourpage.com:8081`
   - **Rocky Linux Nginx:** `http://yourpage.com:8082`

---

## Step 5: Clean Up When Finished

Once you finish practicing, you can pause or completely delete the virtual machines to free up disk space and RAM:

- **Pause a VM (keep your progress):**

```bash
vagrant halt
```

- **Delete a VM completely:**

```bash
vagrant destroy -f
```


