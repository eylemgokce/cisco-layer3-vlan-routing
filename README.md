# Layer 3 Switch ile VLAN Yönlendirme (Inter-VLAN Routing)

Bu proje, Cisco Packet Tracer üzerinde bir Layer 3 (Çok Katmanlı / Multilayer) Switch kullanılarak farklı VLAN'lar (Sanal Yerel Ağlar) arasında veri iletiminin (Inter-VLAN Routing) nasıl yapılacağını göstermektedir. 

Geleneksel "Router-on-a-Stick" yapısı yerine, yönlendirme işlemi donanımsal olarak Layer 3 Switch üzerindeki Sanal Switch Arayüzleri (SVI) üzerinden gerçekleştirilmiştir.

## 📌 Topoloji Özeti

Projede aşağıdaki cihazlar kullanılmıştır:
* **1 x Multilayer Switch (3560-24PS):** VLAN'lar arası yönlendirmeyi (routing) yapan merkez cihaz.
* **2 x Layer 2 Switch (2960-24TT):** Uç cihazları ağa bağlayan ve VLAN etiketlemesini yapan kenar anahtarlar (Switch0 ve Switch1).
* **2 x PC:** Test işlemleri için farklı VLAN'lara atanmış uç cihazlar (PC0 ve PC1).

## 📇 IP ve VLAN Şeması

| Cihaz | Arayüz | VLAN | IP Adresi | Alt Ağ Maskesi (Subnet) | Varsayılan Ağ Geçidi (Gateway) |
| :--- | :--- | :--- | :--- | :--- | :--- |
| **PC0** | FastEthernet0 | VLAN 10 | 192.168.10.5 | 255.255.255.0 | 192.168.10.1 |
| **PC1** | FastEthernet0 | VLAN 20 | 192.168.20.5 | 255.255.255.0 | 192.168.20.1 |
| **L3 Switch** | Vlan 10 (SVI) | VLAN 10 | 192.168.10.1 | 255.255.255.0 | - |
| **L3 Switch** | Vlan 20 (SVI) | VLAN 20 | 192.168.20.1 | 255.255.255.0 | - |

---

## ⚙️ Cihaz Yapılandırma Adımları

Aşağıda cihazlara girilen komutların adım adım açıklamaları bulunmaktadır.

### 1. Switch0 (Sol Kenar Switch) Yapılandırması
Bu switch üzerinde VLAN'lar oluşturulmuş, PC0 VLAN 10'a dahil edilmiş ve Layer 3 Switch'e giden port Trunk olarak ayarlanmıştır.

```text
Switch(config)# vlan 10
Switch(config-vlan)# vlan 20
Switch(config-vlan)# exit

! PC0'ın bağlı olduğu portu VLAN 10'a alma
Switch(config)# interface fa0/1
Switch(config-if)# switchport mode access
Switch(config-if)# switchport access vlan 10
Switch(config-if)# exit

! Layer 3 Switch'e bağlanan portu Trunk yapma
Switch(config)# interface fa0/3
Switch(config-if)# switchport mode trunk
```

### 2. Switch1 (Sağ Kenar Switch) Yapılandırması

Benzer şekilde VLAN'lar oluşturulmuş, PC1 VLAN 20'ye dahil edilmiş ve üst switch'e giden bağlantı Trunk yapılmıştır.
```text
Switch(config)# vlan 10
Switch(config-vlan)# vlan 20
Switch(config-vlan)# exit

! PC1'in bağlı olduğu portu VLAN 20'ye alma
Switch(config)# interface fa0/1
Switch(config-if)# switchport mode access
Switch(config-if)# switchport access vlan 20
Switch(config-if)# exit

! Layer 3 Switch'e bağlanan portu Trunk yapma
Switch(config)# interface fa0/3
Switch(config-if)# switchport mode trunk
```

### 3. Multilayer Switch (Layer 3) Yapılandırması

Burada VLAN'lar için SVI (Switch Virtual Interface) oluşturularak IP adresleri (Gateway IP'leri) verilmiş ve cihazın yönlendirme (routing) özelliği aktif edilmiştir.
```text
! VLAN 10 için Gateway oluşturma
Switch(config)# interface vlan 10
Switch(config-if)# ip address 192.168.10.1 255.255.255.0
Switch(config-if)# no shutdown
Switch(config-if)# exit

! VLAN 20 için Gateway oluşturma
Switch(config)# interface vlan 20
Switch(config-if)# ip address 192.168.20.1 255.255.255.0
Switch(config-if)# no shutdown
Switch(config-if)# exit

! Yönlendirmeyi (Routing) Aktifleştirme
Switch(config)# ip routing
```
### 4. Doğrulama (Verification)

Layer 3 Switch üzerinde show ip route komutu çalıştırıldığında cihazın her iki ağı da (192.168.10.0 ve 192.168.20.0) doğrudan bağlı (Connected - C) olarak tanıdığı görülmüştür. Bu durum Inter-VLAN routing'in başarılı bir şekilde çalışmaya hazır olduğunu gösterir.
```text
Switch# show ip route
...
Gateway of last resort is not set

C    192.168.10.0/24 is directly connected, Vlan10
C    192.168.20.0/24 is directly connected, Vlan20
```

Test için: PC0 üzerinden Komut İstemini açıp ping 192.168.20.5 komutu ile PC1'e erişim sağlanıp sağlanmadığı kontrol edilebilir. İlk birkaç paket ARP çözümlemesi nedeniyle düşebilir (Request timed out), sonrakiler başarılı olacaktır.
