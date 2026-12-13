# Panduan Demo K3s Single Node di Laptop Lokal

Panduan ini berisi perintah **bawaan Linux dan Kubernetes (`k3s kubectl`)** tanpa mengeksekusi file `.sh` lokal. Seluruh file konfigurasi dan manifest YAML disimpan terpisah di folder `manifests/`.

---

## 1. Instalasi K3s di Laptop Lokal

Salin konfigurasi K3s ke `/etc/rancher/k3s/config.yaml`, lalu instal K3s (Traefik Ingress, ServiceLB, `local-path` Storage, dan `metrics-server` aktif secara bawaan):

```bash
sudo mkdir -p /etc/rancher/k3s
sudo cp manifests/k3s-config.yaml /etc/rancher/k3s/config.yaml

curl -sfL https://get.k3s.io | sh -
sudo systemctl enable --now k3s
```

Verifikasi node dan komponen bawaan K3s sudah `Ready`:

```bash
sudo k3s kubectl get nodes
sudo k3s kubectl get pods -A
```

---

## 2. Konfigurasi `/etc/hosts` Lokal

Agar domain demo dapat diakses dari browser atau `curl` di laptop lokal:

```bash
echo "127.0.0.1 wp.percobaan.ac.id blog.percobaan.ac.id" | sudo tee -a /etc/hosts
```

---

## 3. Deploy MariaDB (`database`)

```bash
sudo k3s kubectl apply -f manifests/01-mariadb.yaml
sudo k3s kubectl get pods -n database -w
```

---

## 4. Deploy WordPress + Dedicated MariaDB (`wp.percobaan.ac.id`)

```bash
sudo k3s kubectl apply -f manifests/02-wordpress.yaml
sudo k3s kubectl get pods -n wp-wppercobaan -w
```

Akses di browser atau uji dengan `curl`:

```bash
curl -I http://wp.percobaan.ac.id
```

---

## 5. Deploy WordPress Blog + Shared MariaDB (`blog.percobaan.ac.id`)

Pastikan pod MariaDB di namespace `wp-wppercobaan` sudah berstatus `Running`, lalu buat database dan user untuk blog langsung di dalam pod MariaDB:

```bash
MARIADB_POD=$(sudo k3s kubectl get pods -n wp-wppercobaan -l app=mariadb-wppercobaan -o jsonpath='{.items[0].metadata.name}')

sudo k3s kubectl exec -n wp-wppercobaan "$MARIADB_POD" -- mysql -uroot -p"StrongRootPassword123!" -e "
CREATE DATABASE IF NOT EXISTS wp_db_blogpercobaan CHARACTER SET utf8 COLLATE utf8_unicode_ci;
CREATE USER IF NOT EXISTS 'wp_user_blogpercobaan'@'%' IDENTIFIED BY 'StrongBlogPassword123!';
GRANT ALL PRIVILEGES ON wp_db_blogpercobaan.* TO 'wp_user_blogpercobaan'@'%';
FLUSH PRIVILEGES;
"
```

Setelah database siap, deploy manifest WordPress Blog:

```bash
sudo k3s kubectl apply -f manifests/03-wordpress-blog.yaml
sudo k3s kubectl get pods -n wordpress-blogpercobaan -w
```

Uji akses:

```bash
curl -I http://blog.percobaan.ac.id
```

---

## 6. Demo Scalability & Availability (Single Node)

### A. Manual Scaling

```bash
# Terminal 1 — Pantau perubahan Pod
sudo k3s kubectl get pods -n wp-wppercobaan -w

# Terminal 2 — Scale ke 3 replika dan cek endpoints
sudo k3s kubectl scale deployment wp-wppercobaan -n wp-wppercobaan --replicas=3
sudo k3s kubectl get endpoints wp-svc-wppercobaan -n wp-wppercobaan
```

### B. Auto-Scaling (HPA)

```bash
# Aktifkan HPA (min 1, max 5, target CPU 50%)
sudo k3s kubectl autoscale deployment wp-wppercobaan -n wp-wppercobaan \
  --cpu-percent=50 --min=1 --max=5

# Pantau HPA
sudo k3s kubectl get hpa -n wp-wppercobaan -w
```

### C. Self-Healing (Simulasi Pod Crash)

```bash
# Terminal 1 — Cek HTTP 200 terus-menerus
while true; do
  echo "$(date +%H:%M:%S) -> HTTP $(curl -s -o /dev/null -w '%{http_code}' http://wp.percobaan.ac.id)"
  sleep 1
done

# Terminal 2 — Hapus paksa 1 Pod (K3s otomatis membuat penggantinya)
POD_NAME=$(sudo k3s kubectl get pods -n wp-wppercobaan -l app=wp-wppercobaan -o jsonpath='{.items[0].metadata.name}')
sudo k3s kubectl delete pod "$POD_NAME" -n wp-wppercobaan
```

### D. Zero-Downtime Rolling Restart

```bash
sudo k3s kubectl rollout restart deployment wp-wppercobaan -n wp-wppercobaan
sudo k3s kubectl rollout status deployment wp-wppercobaan -n wp-wppercobaan
```

---

## 7. Pembersihan Setelah Demo

Hapus resource aplikasi jika hanya ingin membersihkan workload:

```bash
sudo k3s kubectl delete -f manifests/03-wordpress-blog.yaml
sudo k3s kubectl delete -f manifests/02-wordpress.yaml
sudo k3s kubectl delete -f manifests/01-mariadb.yaml
```

Atau uninstall K3s sepenuhnya dari laptop:

```bash
/usr/local/bin/k3s-uninstall.sh
```
