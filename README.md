
# Web Application Permission Setup



## Objective

Configure secure ownership and permissions for /opt/webapp.



---



## Step 1: Create System User
```
sudo useradd -r -s /usr/sbin/nologin webapp_user
```


## Step 2: Create System Group
```
sudo groupadd webapp_support
```


## Step 3: Create Regular User and Add to Group
```
sudo useradd -m support1

sudo usermod -aG webapp_support support1

sudo passwd support1
```


## Step 4: Create Directory Structure
```
sudo mkdir -p /opt/webapp/{bin,config,logs}
```


## Step 5: Change Ownership
```
sudo chown -R webapp_user:webapp_support /opt/webapp
```


## Step 6: Set Permissions



# Remove access for others
```
sudo chmod -R o-rwx /opt/webapp
```


# Full access for owner
```
sudo chmod -R u+rwx /opt/webapp
```


# Group permissions
```
sudo chmod 700 /opt/webapp/bin

sudo chmod 750 /opt/webapp/config

sudo chmod 750 /opt/webapp/logs
```


---



## Permission Model

drwx------  bin

drwxr-x---  config

drwxr-x---  logs

### Security Notes

- Principle of Least Privilege applied.

- System user cannot login.

- Others have zero access.
-----------
```
ls -lR /opt/webapp > verification.txt

id webapp_user >> verification.txt

groups support1 >> verification.txt

cat verification.txt
```


