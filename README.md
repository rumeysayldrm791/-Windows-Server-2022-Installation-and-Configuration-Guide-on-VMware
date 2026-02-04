# -Windows-Server-2022-Installation-and-Configuration-Guide-on-VMware
VMware üzerinden windows server 2022 kurulumu açıklanmıştır
Projenin Amacı
Çalışmanın temel amacı, Windows Server 2022'nin kurulum ve yapılandırma adımlarını uygulamalı olarak öğrenmektir. Bu kapsamda hedeflenen kazanımlar şunlardır:

Sanallaştırma becerilerini geliştirmek.

Disk yönetimi ve RAID (1 ve 5) konfigürasyonlarını gerçekleştirmek.


Active Directory, DHCP ve DNS gibi temel sunucu görevlerini yapılandırmak.


IIS (Internet Information Services) rolünü ekleyerek web sunucusu yönetimi yapmak.

PowerShell kullanarak temel otomasyon ve komut satırı yönetimi yetkinliği kazanmak.

 Kullanılan Teknolojiler

İşletim Sistemi: Windows Server 2022 


Sanallaştırma Yazılımı: VMware Workstation Pro 16 


Sunucu Rolleri: IIS, DNS Server, DHCP Server 


Araçlar: PowerShell, Komut İstemi (CMD) 

 Kurulum ve Yapılandırma Özeti

Sanal Makine Hazırlığı: VMware üzerinde 2 GB RAM, NVMe disk tipi ve NAT ağ yapılandırması ile yeni bir sanal makine oluşturulmuştur.


İşletim Sistemi Kurulumu: Windows Server 2022 ISO dosyası bağlanarak standart kurulum adımları ve Administrator şifre belirleme işlemleri tamamlanmıştır.


Ağ Ayarları: Sunucuya sabit IP adresi tanımlanmış ve ağ bağlantıları doğrulanmıştır.


Depolama: Disk yönetimi üzerinden RAID 1 ve RAID 5 yapılandırmaları test edilmiştir.


Servislerin Kurulumu: "Add Roles and Features" sihirbazı kullanılarak DNS, DHCP ve IIS rolleri aktif edilmiştir.


Web Sunucusu: IIS üzerinde "Test Web" ve "Örnek Site" adında yeni web siteleri ve sanal dizinler oluşturulmuştur.

 Sonuç ve Değerlendirme
Bu çalışma sayesinde sunucu sistemlerinin temel taşları olan ağ yönetimi, kullanıcı hesapları kontrolü ve servislerin eklenmesi süreçleri deneyimlenmiştir. Özellikle IIS yapılandırması ve HTML dosyalarının yönetimi gibi pratik sorunların çözümünde teknik yetkinlik kazanılmıştır.
