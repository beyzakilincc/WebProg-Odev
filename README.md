Web Programlama Proje Ödevi
B241210381 Beyza Kılınç 1.Öğretim B Grubu https://github.com/beyzakilincc/WebProg-Odev.git
1. Projenin Tanıtımı:
Projeyi .NET 10, ASP.NET Core MVC ve Web API, Entity Framework Core, Identity, PostgreSQL ve Bootstrap 5 kullanarak yaptım. 
Temel amacım veteriner kliniğindeki randevu, hekim, evcil hayvan aşı/muayene takibi ve ciro süreçlerini tek yerde toplamak. 
Sistemde kullanıcılar rollerine göre ayrılıyor; müşteriler hayvanlarını ve aşı durumlarını görüp tarih ve hizmete göre uygun hekim 
ve saat arayabiliyor, klinik sahibi ise hekim ekleyip çalışma saatlerini güncelliyor, randevu durumlarını değiştiriyor, aşı/muayene 
notu giriyor ve hizmetlere göre ciro raporuna bakabiliyor. Admin ise sistemde olup bitenlerden haberdar olan en üst düzey yetkili.
Her role göre ilgili işlemler gerçekleştiriliyor. Bu şekilde bir düzen sağlamış oldum.
2. ER Diyagramı:
Sistemin merkezinde ASP.NET Core Identity’nin AspNetUsers ve rol/claim/token tabloları duruyor; bizim projede kullanıcılar RolTipi ve rollerle ayrılıyor ama sonuçta hepsi tek bir kullanıcı kimliği (Id) üzerinden sisteme bağlanıyor. Müşteri tarafında bir kullanıcının birden fazla evcil hayvanı (EvcilHayvanlar) olabiliyor, her hayvanın da geçmiş/yaklaşan aşıları (AsiKayitlari) ve muayene notları (MuayeneNotlari) ayrı tablolarda tutuluyor. Klinik tarafında ise hizmetler (Hizmetler) hekimlerle (Hekimler) eşleşiyor, her hekimin haftalık çalışma aralıkları HekimMusaitlikler tablosunda saklanıyor. Randevu alındığında Randevular tablosu müşteri, evcil hayvan, hizmet ve hekimi bir araya getiriyor; HizmetIdnin hem hekimde hem randevuda durması da ileride hekimin uzmanlığı/hizmeti değişse bile eski randevu kaydının bozulmaması için pratik bir tercih. MCP tarafındaki anahtar ve oturum servisleri ise DB’de tablo açmadan bellek/DataProtection üzerinden AspNetUsers.Id ile eşleşip araçlara yetki veriyor.
<img width="1281" height="692" alt="Ekran görüntüsü 2026-12-18 141345" src="https://github.com/user-attachments/assets/f058faf2-a6ff-4cbb-a534-1511ae3589be" />
4. Ekran Görüntüleri:
<img width="1781" height="816" alt="Ekran görüntüsü 2026-12-16 200953" src="https://github.com/user-attachments/assets/460b581e-99ff-483a-a598-b1a89e5daddd" />
Müşteri Paneli:
<img width="1715" height="867" alt="Ekran görüntüsü 2026-12-18 134517" src="https://github.com/user-attachments/assets/863a9d91-b25d-4c0c-8ace-f847b1fe1190" />
<img width="1883" height="736" alt="Ekran görüntüsü 2026-12-18 134530" src="https://github.com/user-attachments/assets/81516817-b358-4c31-8d2c-2cb809bd7e93" />
<img width="1177" height="702" alt="Ekran görüntüsü 2026-12-17 152932" src="https://github.com/user-attachments/assets/f4df7e5d-271f-4d23-b53a-efa6269989c1" />
<img width="1757" height="837" alt="image" src="https://github.com/user-attachments/assets/dd20d3f0-ccff-4961-a2f8-8d62377f7d76" />
Klinik Sahibi Paneli:
<img width="1755" height="860" alt="Ekran görüntüsü 2026-12-17 153113" src="https://github.com/user-attachments/assets/a3e190d3-e048-4d61-b552-731abf89e8c5" />
<img width="1817" height="793" alt="Ekran görüntüsü 2026-12-17 153207" src="https://github.com/user-attachments/assets/a23c7c3e-47cc-46ba-ab64-7ae4c9518168" />
<img width="1796" height="830" alt="Ekran görüntüsü 2026-12-17 153217" src="https://github.com/user-attachments/assets/fabff476-0e22-4c35-aee3-45364269ac99" />
<img width="1747" height="843" alt="Ekran görüntüsü 2026-12-17 153145" src="https://github.com/user-attachments/assets/46f84f62-617b-47cc-ac29-0039f4a75c5a" />
Admin Paneli:
<img width="1707" height="822" alt="Ekran görüntüsü 2026-12-17 153235" src="https://github.com/user-attachments/assets/c3e446ce-651b-417c-93a2-7358fee63798" />
<img width="1737" height="867" alt="Ekran görüntüsü 2026-12-17 153250" src="https://github.com/user-attachments/assets/10b88503-8004-4a80-be8c-0ecb3d5fdd92" />
<img width="1738" height="772" alt="Ekran görüntüsü 2026-12-17 153302" src="https://github.com/user-attachments/assets/fd16f362-2ec3-4766-beb3-5e887b77acbf" />
5. REST API Uçları ve örnek bir istek/cevap:
<img width="1777" height="620" alt="Ekran görüntüsü 2026-12-17 152821" src="https://github.com/user-attachments/assets/33bfa219-fe93-4565-98df-a8bc3b449a6d" />
<img width="1832" height="427" alt="Ekran görüntüsü 2026-12-17 152839" src="https://github.com/user-attachments/assets/a937c573-f222-4f9b-86e8-0ed9be42b446" />
<img width="897" height="245" alt="Ekran görüntüsü 2026-12-17 153019" src="https://github.com/user-attachments/assets/5c50a635-69d9-43d4-bb44-e9a5cc96bf16" />
<img width="1670" height="325" alt="Ekran görüntüsü 2026-12-17 153033" src="https://github.com/user-attachments/assets/634b779b-107f-4aa5-bf9f-e9aa58134ebb" />
<img width="1722" height="510" alt="Ekran görüntüsü 2026-12-17 153100" src="https://github.com/user-attachments/assets/484c9258-e466-4ba7-a665-bbf005a5e639" />
6. MCP Araçları ve çağırılmalarının ekran görüntüsü:
<img width="1356" height="542" alt="Ekran görüntüsü 2026-12-18 134210" src="https://github.com/user-attachments/assets/77ce940c-1607-420b-8a7d-2f2d5d6f5cea" />
  <img width="1425" height="571" alt="Ekran görüntüsü 2026-12-18 134216" src="https://github.com/user-attachments/assets/0bf5f6f2-8d09-42ae-914e-d5913de984f6" />
  <img width="1230" height="692" alt="Ekran görüntüsü 2026-12-18 134257" src="https://github.com/user-attachments/assets/290ee742-7a87-490e-9bc7-4e8a7d0a776b" />
  <img width="1325" height="536" alt="Ekran görüntüsü 2026-12-18 134249" src="https://github.com/user-attachments/assets/96ece5ac-1aa5-4235-a5ec-6340089f336b" />
  <img width="1368" height="576" alt="Ekran görüntüsü 2026-12-18 134317" src="https://github.com/user-attachments/assets/0390de78-5273-426e-97be-d738564a71e9" />
  <img width="1323" height="590" alt="Ekran görüntüsü 2026-12-18 134313" src="https://github.com/user-attachments/assets/e6da6467-f743-42f3-9ebe-91de6f9ac2a6" />








