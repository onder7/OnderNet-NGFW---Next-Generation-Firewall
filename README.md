# OnderNet NGFW - Next Generation Firewall

Modern, web tabanlı, Alpine Linux üzerinde çalışan profesyonel firewall ve UTM çözümü.

<img width="704" height="872" alt="image" src="https://github.com/user-attachments/assets/344ed31d-98df-4425-951b-30e87366d892" />
<img width="1050" height="910" alt="image" src="https://github.com/user-attachments/assets/02172af9-e968-4b5d-8c4b-865282f31e8f" />
<img width="908" height="909" alt="image" src="https://github.com/user-attachments/assets/202f0fdc-a199-4aad-9310-2d16420e3273" />
<img width="930" height="845" alt="image" src="https://github.com/user-attachments/assets/89183e99-7ace-4ef3-a541-696a5d2febf2" />
<img width="911" height="600" alt="image" src="https://github.com/user-attachments/assets/00eab276-8b4d-4ab3-98a9-8b27e2f9da87" />
<img width="923" height="898" alt="image" src="https://github.com/user-attachments/assets/3c104453-ebcf-4a45-be13-0f95bfca6ac9" />
<img width="1727" height="418" alt="image" src="https://github.com/user-attachments/assets/c50dd21d-a01e-4ca0-a16e-a3e9a085a41c" />


## 🎯 Proje Özeti

OnderNet NGFW, küçük ve orta ölçekli işletmeler için tasarlanmış, kullanımı kolay, güçlü ve hafif bir firewall/UTM sistemidir. FastAPI backend ve Vue 3 frontend ile modern web teknolojileri kullanılarak geliştirilmiştir.

## ✨ Özellikler

### 🔥 Firewall Yönetimi
- **User Rules**: Kullanıcı tanımlı firewall kuralları (INPUT, FORWARD, OUTPUT)
- **System Rules**: Sistem kritik kuralları (SSH, HTTP, API erişimi)
- **Zones**: Network zone tanımlama ve yönetimi (WAN, LAN, DMZ, vb.)
- **NAT & Port Forwarding**: SNAT, DNAT, Masquerade, Port yönlendirme
- **Real-time Apply**: Kuralları anında uygulama
- **Priority System**: Kural önceliklendirme

### 🌐 Network Yönetimi
- **Interface Management**: Network interface yapılandırma (Static, DHCP, PPPoE)
- **DHCP Server**: Dinamik IP dağıtımı, statik lease'ler
- **DNS Server**: DNS proxy, custom DNS kayıtları
- **PPPoE Support**: DSL/Fiber bağlantı desteği
- **VLAN Support**: 802.1Q VLAN yapılandırma

### 🛡️ Güvenlik
- **Content Filter**: Domain bazlı içerik filtreleme
- **DoH/DoT Blocking**: DNS over HTTPS/TLS engelleme
- **User Management**: Rol tabanlı kullanıcı yönetimi (Admin, Operator, Viewer)
- **Authentication**: JWT token tabanlı kimlik doğrulama
- **Password Hashing**: SHA256 ile şifre güvenliği

### 📊 Monitoring & Logs
- **Dashboard**: Sistem kaynakları, network trafiği, bağlı cihazlar
- **Real-time Traffic Graphs**: WAN/LAN trafik grafikleri (Chart.js)
- **Live Logs**: Gerçek zamanlı sistem logları
- **Network Info**: WAN/LAN/Management IP adresleri
- **Service Status**: Servis durumları ve yönetimi

### 💾 Backup & Restore
- **Web-based Backup**: Web arayüzünden backup oluşturma
- **Automated Backups**: Cron ile otomatik yedekleme
- **One-click Restore**: Tek tıkla geri yükleme
- **Download Backups**: Backupları bilgisayara indirme
- **Auto Cleanup**: 30 günden eski backupları otomatik temizleme

### 🚀 Deployment
- **One-command Install**: Tek komutla kurulum
- **Portable**: Herhangi bir Alpine Linux'a kurulabilir
- **Configuration Migration**: Ayarları kolayca taşıma
- **Documentation**: Detaylı kurulum ve kullanım kılavuzları

## 🏗️ Mimari

### Backend
- **Framework**: FastAPI (Python 3.12)
- **Web Server**: Uvicorn
- **Firewall**: nftables
- **DHCP/DNS**: dnsmasq
- **Config Storage**: JSON dosya tabanlı
- **Template Engine**: Jinja2

### Frontend
- **Framework**: Vue 3 (Composition API)
- **Language**: TypeScript
- **State Management**: Pinia
- **Routing**: Vue Router
- **Charts**: Chart.js
- **HTTP Client**: Axios
- **Build Tool**: Vite (Rolldown)

### Sistem
- **OS**: Alpine Linux 3.24.0
- **Init System**: OpenRC
- **Reverse Proxy**: Nginx
- **Python Env**: Virtual Environment (.venv)

## 📦 Kurulum

### Hızlı Kurulum (Yeni Cihaz)

#### 1. Deployment Paketi Hazırlama (Windows)

```powershell
cd C:\Users\OnderL\Desktop\alpinengw
powershell -ExecutionPolicy Bypass -File deployment\prepare-deployment.ps1
```

#### 2. Paketi Yeni Cihaza Kopyalama

```bash
scp alpine-ngfw-deployment-*.tar.gz root@NEW_IP:/root/
```

#### 3. Yeni Cihazda Kurulum

```bash
ssh root@NEW_IP
cd /root
tar -xzf alpine-ngfw-deployment-*.tar.gz
cd deployment-package
sh install.sh
```

✅ Kurulum tamamlandı! Web arayüzü: `http://NEW_IP`

### Manuel Kurulum

Detaylı kurulum için: [DEPLOYMENT-GUIDE.md](deployment/DEPLOYMENT-GUIDE.md)

## 🎮 Kullanım

### İlk Giriş

- **URL**: `http://DEVICE_IP`
- **Kullanıcı**: `admin`
- **Şifre**: `admin123`

⚠️ İlk girişte şifreyi değiştirin!

### Temel Yapılandırma

1. **Network Ayarları**
   - Interfaces sayfasından WAN/LAN interface'lerini yapılandırın
   - PPPoE kullanıyorsanız PPPoE ayarlarını yapın

2. **Zones Tanımlama**
   - Zones sayfasından network zone'larını oluşturun
   - Her zone için interface atayın

3. **Firewall Kuralları**
   - Firewall sayfasından kuralları ekleyin
   - System Rules'u gözden geçirin
   - Apply Rules ile kuralları uygulayın

4. **DHCP/DNS**
   - DHCP server'ı etkinleştirin
   - IP aralığı ve DNS sunucularını ayarlayın
   - Statik lease'ler ekleyin

5. **NAT & Port Forwarding**
   - NAT sayfasından SNAT/DNAT kuralları ekleyin
   - Port yönlendirme yapılandırın

6. **Backup**
   - Backup sayfasından ilk backup'ı alın
   - Otomatik backup kurun (SSH ile)

## 📁 Dizin Yapısı

```
alpinengw/
├── alpine-ngfw-ui/          # Frontend (Vue 3 + TypeScript)
│   ├── src/
│   │   ├── api/            # API client'ları
│   │   ├── components/     # Vue componentleri
│   │   ├── views/          # Sayfa componentleri
│   │   ├── stores/         # Pinia store'ları
│   │   └── router/         # Vue Router
│   └── dist/               # Build çıktısı
│
├── temp_backend/            # Backend (FastAPI + Python)
│   ├── app/
│   │   ├── api/           # API endpoint'leri
│   │   ├── models/        # Pydantic modelleri
│   │   ├── services/      # İş mantığı servisleri
│   │   ├── templates/     # Jinja2 template'leri
│   │   └── core/          # Core yapılandırma
│   ├── main.py            # FastAPI uygulaması
│   └── requirements.txt   # Python bağımlılıkları
│
├── backup-restore/          # Backup sistemi
│   ├── backup.sh          # Backup scripti
│   ├── restore.sh         # Restore scripti
│   ├── auto-backup-cron.sh # Otomatik backup kurulum
│   └── README.md          # Backup dokümantasyonu
│
├── deployment/              # Deployment araçları
│   ├── install.sh         # Otomatik kurulum scripti
│   ├── prepare-deployment.ps1  # Paket hazırlama (Windows)
│   ├── DEPLOYMENT-GUIDE.md     # Detaylı kurulum kılavuzu
│   └── QUICK-START.md          # Hızlı başlangıç
│
├── README.md               # Bu dosya
├── PROJECT_STATUS.md       # Proje durumu
└── DEPLOYMENT.md           # Deployment notları
```

## 🔧 Geliştirme

### Gereksinimler

- Python 3.12+
- Node.js 18+
- npm 9+
- Alpine Linux 3.24.0 (production için)

### Backend Geliştirme

```bash
cd temp_backend
python3 -m venv .venv
source .venv/bin/activate  # Linux/Mac
# veya
.venv\Scripts\activate     # Windows

pip install -r requirements.txt
uvicorn main:app --reload --host 0.0.0.0 --port 8000
```

### Frontend Geliştirme

```bash
cd alpine-ngfw-ui
npm install
npm run dev
```

Frontend: `http://localhost:5173`  
Backend API: `http://localhost:8000`

### Build

```bash
cd alpine-ngfw-ui
npm run build
```

Build çıktısı: `alpine-ngfw-ui/dist/`

## 📊 API Dokümantasyonu

FastAPI otomatik dokümantasyon:
- Swagger UI: `http://DEVICE_IP:8000/docs`
- ReDoc: `http://DEVICE_IP:8000/redoc`

### Ana Endpoint'ler

- `/api/auth/login` - Kullanıcı girişi
- `/api/firewall/*` - Firewall yönetimi
- `/api/zones/*` - Zone yönetimi
- `/api/nat/*` - NAT yönetimi
- `/api/dhcp-dns/*` - DHCP/DNS yönetimi
- `/api/interfaces/*` - Interface yönetimi
- `/api/content-filter/*` - İçerik filtreleme
- `/api/users/*` - Kullanıcı yönetimi
- `/api/backup/*` - Backup yönetimi
- `/api/system/*` - Sistem bilgileri
- `/api/logs/*` - Log yönetimi

## 🔐 Güvenlik

### Varsayılan Ayarlar

- Admin şifresi: `admin123` (değiştirin!)
- Management interface: `eth9` (192.168.99.0/24)
- SSH port: `22`
- Web port: `80`
- API port: `8000`

### Güvenlik Önerileri

1. ✅ İlk kurulumda admin şifresini değiştirin
2. ✅ Management interface'i sadece güvenli ağdan erişilebilir yapın
3. ✅ Gereksiz servisleri kapatın
4. ✅ Düzenli backup alın
5. ✅ Firewall kurallarını gözden geçirin
6. ✅ SSH key authentication kullanın
7. ✅ Fail2ban kurmayı düşünün

## 💾 Backup & Restore

### Web Arayüzünden

1. Backup sayfasına gidin
2. "Create Backup" butonuna tıklayın
3. Backup'ı indirin (Download)
4. Gerektiğinde Restore edin

### Komut Satırından

```bash
# Backup al
ngfw-backup

# Backupları listele
ls -lh /root/ngfw-backups/

# Restore et
ngfw-restore ngfw-backup-YYYYMMDD_HHMMSS.tar.gz

# Otomatik backup kur
cd /root/backup-restore
./auto-backup-cron.sh
```

### Backup İçeriği

- `/etc/ngfw/config.json` - Tüm sistem ayarları
- `/etc/network/interfaces` - Network ayarları
- `/etc/ppp/` - PPPoE ayarları
- `/etc/nginx/` - Web server config
- `/etc/init.d/ngfw-api` - API servisi
- `/var/lib/misc/dnsmasq.leases` - DHCP kiraları

## 🚀 Deployment

### Production Deployment

```bash
# Backend
scp -r temp_backend/* root@DEVICE_IP:/opt/alpine-ngfw/backend/
ssh root@DEVICE_IP "/etc/init.d/ngfw-api restart"

# Frontend
cd alpine-ngfw-ui
npm run build
scp -r dist/* root@DEVICE_IP:/opt/alpine-ngfw/ui/
ssh root@DEVICE_IP "chmod -R 755 /opt/alpine-ngfw/ui/ && rc-service nginx restart"
```

### Yeni Cihaza Kurulum

Detaylı bilgi için: [deployment/QUICK-START.md](deployment/QUICK-START.md)

## 📈 Sistem Gereksinimleri

### Minimum
- CPU: 1 core
- RAM: 512 MB
- Disk: 2 GB
- Network: 2x Ethernet

### Önerilen
- CPU: 2 cores
- RAM: 1 GB
- Disk: 8 GB
- Network: 3x Ethernet (WAN, LAN, Management)

## 🛠️ Servis Yönetimi

```bash
# API Servisi
/etc/init.d/ngfw-api {start|stop|restart|status}

# Web Server
/etc/init.d/nginx {start|stop|restart|status}

# Firewall
/etc/init.d/nftables {start|stop|restart|status}

# DHCP/DNS
/etc/init.d/dnsmasq {start|stop|restart|status}

# Tüm servisleri kontrol et
rc-status
```

## 📝 Loglar

```bash
# API logları
tail -f /var/log/ngfw/api.log

# Nginx logları
tail -f /var/log/nginx/access.log
tail -f /var/log/nginx/error.log

# Sistem logları
tail -f /var/log/messages

# Firewall logları
dmesg | grep -i nft

# Backup logları
tail -f /var/log/ngfw-backup.log
```

## 🐛 Sorun Giderme

### Web arayüzüne erişilemiyor

```bash
# Nginx durumunu kontrol et
/etc/init.d/nginx status
/etc/init.d/nginx restart

# Port kontrolü
netstat -tlnp | grep :80
```

### API çalışmıyor

```bash
# API durumunu kontrol et
/etc/init.d/ngfw-api status

# Logları kontrol et
tail -50 /var/log/ngfw/api.log

# Manuel başlat (debug)
cd /opt/alpine-ngfw/backend
source .venv/bin/activate
uvicorn main:app --host 0.0.0.0 --port 8000
```

### Firewall kuralları uygulanmıyor

```bash
# Kuralları kontrol et
nft list ruleset

# nftables'ı yeniden başlat
/etc/init.d/nftables restart

# Config dosyasını kontrol et
cat /etc/ngfw/config.json | python3 -m json.tool
```

## 📚 Dokümantasyon

- [DEPLOYMENT-GUIDE.md](deployment/DEPLOYMENT-GUIDE.md) - Detaylı kurulum kılavuzu
- [QUICK-START.md](deployment/QUICK-START.md) - Hızlı başlangıç
- [PROJECT_STATUS.md](PROJECT_STATUS.md) - Proje durumu ve özellikler
- [backup-restore/README.md](backup-restore/README.md) - Backup sistemi
- [backup-restore/WEB-UI-GUIDE.md](backup-restore/WEB-UI-GUIDE.md) - Web arayüzü backup kılavuzu

## 🎯 Roadmap

### Tamamlanan Özellikler ✅
- [x] Firewall yönetimi (User & System Rules)
- [x] Zone yönetimi
- [x] NAT & Port Forwarding
- [x] DHCP/DNS server
- [x] Interface yönetimi (Static, DHCP, PPPoE)
- [x] Content filtering
- [x] User management
- [x] Dashboard & monitoring
- [x] Real-time logs
- [x] Backup & restore (Web + CLI)
- [x] Deployment automation

### Planlanan Özellikler 🚧
- [ ] VPN (OpenVPN, WireGuard, IPSec)
- [ ] QoS (Traffic shaping)
- [ ] IDS/IPS (Suricata)
- [ ] Advanced monitoring (Grafana)
- [ ] Multi-WAN & Load balancing
- [ ] Captive portal
- [ ] SSL/TLS inspection
- [ ] Reporting & statistics
- [ ] Email notifications
- [ ] 2FA authentication

## 🤝 Katkıda Bulunma

Bu proje şu an aktif geliştirme aşamasındadır. Katkılarınızı bekliyoruz!

## 📄 Lisans

Bu proje özel kullanım içindir.

## 👤 Geliştirici

**OnderNET NGFW Team**

## 🙏 Teşekkürler

- Alpine Linux Community
- FastAPI Team
- Vue.js Team
- Chart.js Team
- nftables Project

## 📞 Destek
onder7@gmail.com
https://ondernet.net
Sorun yaşarsanız:
1. Logları kontrol edin
2. Dokümantasyonu gözden geçirin
3. Backup'tan restore edin
4. Issue açın

---

**Versiyon**: 1.0.0  
**Son Güncelleme**: 29 Aralık 2025  
**Durum**: Production Ready ✅
