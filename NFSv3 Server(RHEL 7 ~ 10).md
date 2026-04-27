```
#!/bin/bash

# Check if running as root
if [ "$EUID" -ne 0 ]; then
  echo "Error: Please run this script as root."
  exit 1
fi

# Interactively get client information
read -p "Enter the client IP or network allowed to access (e.g., 192.168.1.0/24 or *): " CLIENT_CONFIG

# 1. Install nfs-utils (Uses yum for compatibility across RHEL 7-10)
echo "--- Installing nfs-utils ---"
yum install -y nfs-utils

# 2. Start and enable rpcbind (Required for NFSv3, recommended for NFSv4)
echo "--- Starting and enabling rpcbind ---"
systemctl start rpcbind
systemctl enable rpcbind

# 3. Start and enable nfs-server
echo "--- Starting and enabling nfs-server ---"
systemctl start nfs-server
systemctl enable nfs-server

# 4. Create shared directory
SHARE_DIR="/nfsshare"
if [ ! -d "$SHARE_DIR" ]; then
    echo "--- Creating shared directory: $SHARE_DIR ---"
    mkdir -p "$SHARE_DIR"
fi

# 5. Set permissions (Adapting for RHEL 9/10)
# RHEL 7/8 uses 'nfsnobody', while RHEL 9/10 uses 'nobody'
if id "nfsnobody" >/dev/null 2>&1; then
    NFS_USER="nfsnobody"
else
    NFS_USER="nobody"
fi
echo "--- Setting directory ownership to $NFS_USER ---"
chown -R $NFS_USER:$NFS_USER "$SHARE_DIR"
chmod 777 "$SHARE_DIR"

# 6. Configure exports file
# Using sync and no_subtree_check for better stability
echo "--- Configuring /etc/exports ---"
if grep -q "$SHARE_DIR" /etc/exports; then
    echo "Warning: Configuration already exists in /etc/exports, skipping."
else
    echo "$SHARE_DIR $CLIENT_CONFIG(rw,sync,no_subtree_check)" >> /etc/exports
fi

# 7. Re-export the shared directories
echo "--- Refreshing export table ---"
exportfs -r

# 8. Configure firewall policies
echo "--- Configuring firewall services ---"
# For NFSv3, services nfs, mountd, and rpc-bind must be allowed
for service in nfs mountd rpc-bind; do
    firewall-cmd --permanent --add-service=$service
done
firewall-cmd --reload

echo "--------------------------------------------------"
echo "NFS Server configuration completed successfully!"
echo "Shared Directory: $SHARE_DIR"
echo "Allowed Client:   $CLIENT_CONFIG"
echo "--------------------------------------------------"
exportfs -v
```
<br />