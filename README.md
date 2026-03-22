# AWS EBS Volume Lab — README

## Lab Steps

### Step 1 — Create an EBS Volume
1. Go to **EC2 → Volumes → Create Volume**
2. Configure:
   - **Volume Type:** General Purpose SSD (gp2)
   - **Size:** 1 GiB
3. Add a tag:
   - **Key:**
```
     Name
```
   - **Value:**
```
     My Volume
```
4. Click **Create Volume**

---

### Step 2 — Attach the Volume to the EC2 Instance
1. Select `My Volume` → **Actions → Attach Volume**
2. Choose the **Lab instance** from the Instance field
3. Set **Device name** to:
```
   /dev/sdf
```
4. Click **Attach Volume**

---

### Step 3 — Format, Mount, and Write to the Volume
Connect to your EC2 instance via **EC2 Instance Connect** (AWS Console), then run:
```bash
df -h && \
lsblk && \
sudo mkfs -t ext3 /dev/xvdf && \
sudo mkdir -p /mnt/data-store && \
sudo mount /dev/xvdf /mnt/data-store && \
echo "/dev/xvdf /mnt/data-store ext3 defaults,noatime 1 2" | sudo tee -a /etc/fstab && \
df -h && \
echo "some text has been written" | sudo tee /mnt/data-store/file.txt && \
cat /mnt/data-store/file.txt
```

---

### Step 4 — Create a Snapshot
1. Select `My Volume` → **Actions → Create Snapshot**
2. Add a tag:
   - **Key:**
```
     Name
```
   - **Value:**
```
     My Snapshot
```
3. Click **Create Snapshot**

Then delete the test file to simulate data loss:
```bash
sudo rm -f /mnt/data-store/file.txt && ls /mnt/data-store/
```

---

### Step 5 — Restore Volume from Snapshot
1. Go to **EC2 → Snapshots**, select `My Snapshot`
2. **Actions → Create Volume from Snapshot**
3. Add a tag:
   - **Key:**
```
     Name
```
   - **Value:**
```
     Restored Volume
```
4. Click **Create Volume**

---

### Step 6 — Attach and Verify the Restored Volume
1. Select `Restored Volume` → **Actions → Attach Volume**
2. Choose the **Lab instance**
3. Set **Device name** to:
```
   /dev/sdg
```
4. Click **Attach Volume**

Back in the EC2 instance, run:
```bash
sudo mkdir -p /mnt/data-store2 && \
sudo mount /dev/xvdg /mnt/data-store2 && \
ls /mnt/data-store2/
```

**Expected result:** `file.txt` is present in `/mnt/data-store2/`, restored from the snapshot.
