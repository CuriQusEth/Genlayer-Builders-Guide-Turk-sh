# GenLayer Builders Rehberi

# Başlamadan Önce Gerekenler
- Docker
- WSL
- VSCode
- Rabby Wallet eklentisi
- Node.js (v18 veya üzeri) & npm
- Python (v3.10 veya üzeri)

> **Önemli:** Bu rehberde tüm işlemler **studionet** üzerinde yapılacaktır.

---

# Adım 1 — Kurulum ve Proje Yapısı

## GenLayer CLI'yi Yükle

Öncelikle GenLayer komut satırı aracını global olarak yüklüyoruz:

```bash
npm install -g genlayer
```

## Proje Klasörünü Oluştur

Projen için yeni bir dizin aç ve içine gir:

```bash
mkdir yourProjectName
cd yourProjectName
```

Ardından akıllı sözleşmelerin saklanacağı klasörü hazırla:

```bash
mkdir contracts
```

<img width="914" height="436" alt="mkdir contracts and frontend" src="https://github.com/user-attachments/assets/9cd0d83a-f671-498c-9b7f-387a4a1cea2c" />

---

# Adım 2 — Blockchain Başlatma

## Docker ile GenLayer Zincirini Başlat

```bash
genlayer init
```

<img width="547" height="170" alt="git init" src="https://github.com/user-attachments/assets/5434b45e-94f1-4a20-9c4d-580101f992a9" />

Kurulum sırasında LLM türü ve API anahtarı istenecek. Bu adımlar için:

- **Heurist AI** kullanmanı öneririz
- [https://dev-api-form.heurist.ai](https://dev-api-form.heurist.ai) adresine git
- Kayıt formunda referans kodu olarak **"genlayer"** yaz — ücretsiz kredi kazanırsın
- Aldığın API anahtarını kurulum sırasında gir

### Sorun Yaşarsan

Postgres imajını manuel olarak çekmeyi dene:

```bash
docker pull postgres:17-alpine
```

Bu da çözüm üretmezse Docker arayüzünden imajları elle indirebilirsin:

<img width="941" height="425" alt="manually pull images" src="https://github.com/user-attachments/assets/7a645f23-cb7b-40f7-983e-26adfacbfa03" />

## Zinciri Ayağa Kaldır

Kurulum tamamlandıktan sonra şu komutla blockchain'i başlat:

```bash
genlayer up
```

---

# Adım 3 — Sözleşme Yazma ve Dağıtım

## Sözleşmeni Hazırla

Sözleşme kodunu nasıl yazacağını bilmiyorsan:
- [GenLayer dokümantasyonunu](https://docs.genlayer.com/developers/intelligent-contracts/first-contract) okuyabilirsin
- Ya da [tam dokümantasyon metnini](https://docs.genlayer.com/full-documentation.txt) bir yapay zekaya vererek projen için özel sözleşme yazdırabilirsin

## VSCode ile Dosya Oluştur

Terminalde şu komutu çalıştır:

```bash
code .
```

<img width="753" height="491" alt="image" src="https://github.com/user-attachments/assets/1c8d5e8e-5dd7-4442-88d4-102d79c7113d" />

VSCode açıldığında:
- `contracts` klasörüne sağ tıkla → **Yeni Dosya**
- Dosyayı projenle ilgili bir isimle kaydet (örneğin `fight.py`, zira GenLayer sözleşmeleri Python ile yazılır)
- Sözleşme kodunu yapıştırıp kaydet

## Ağı Studionet Olarak Ayarla

```bash
genlayer network set studionet
```

<img width="595" height="100" alt="create studionet deployer" src="https://github.com/user-attachments/assets/0c35624b-78d7-4ebb-b98d-bd2a7eebd1fa" />

## Dağıtım Hesabı Oluştur

```bash
genlayer account create --name studio-deployer
genlayer account use studio-deployer
```

Bir şifreleme parolası belirlemeniz istenecek — güvenli bir şey seç.

## Sözleşmeyi Yayınla

```bash
genlayer deploy --contract contracts/yourContractName.py
```

Parolanı gir, işlem başarılı olursa sana bir **sözleşme adresi** verilecek. Bunu bir yere not et — ileride `.env` dosyasında kullanacaksın.

---

# Adım 4 — Frontend Geliştirme

## Vue Projesi Oluştur

Ana proje klasöründeyken:

```bash
npm create vite@latest frontend -- --template vue-ts
cd frontend
npm install
```

GenLayer SDK'sını ekle:

```bash
npm install genlayer-js
```

## Ortam Değişkenini Tanımla

`frontend` klasörünün içinde `.env` adında bir dosya oluştur:

<img width="246" height="403" alt="create  env" src="https://github.com/user-attachments/assets/a7e307da-6097-4063-bda5-66cb28d06ace" />

Dosyanın içine şunu yaz:

```env
VITE_CONTRACT_ADDRESS=0xYOUR_COPIED_ADDRESS
```

`0xYOUR_COPIED_ADDRESS` kısmını az önce not ettiğin sözleşme adresiyle değiştir.

## App.vue ve styles.css Düzenlemesi

`frontend/src/styles.css` dosyasını aç ve içini tamamen temizle:

<img width="678" height="353" alt="image" src="https://github.com/user-attachments/assets/4278211a-e2d3-4f97-b968-aaeba6372ebd" />

Asıl frontend kodun `App.vue` dosyasına girecek. Buraya yazmak için yapay zekadan yardım alabilirsin:

<img width="824" height="443" alt="image" src="https://github.com/user-attachments/assets/dd02b2e8-c994-4f50-a6e4-dacc550346bc" />

## Projeyi Tarayıcıda Aç

`frontend` dizinindeyken:

```bash
npm run dev
```

<img width="521" height="250" alt="image" src="https://github.com/user-attachments/assets/13377652-c907-4b7b-b893-7c5d05ca2bcc" />

Terminal sana [http://localhost:5173/](http://localhost:5173/) gibi bir adres verecek. Tarayıcıdan aç ve her şeyin çalışıp çalışmadığını test et.

<img width="958" height="448" alt="image" src="https://github.com/user-attachments/assets/4afb130c-7986-4130-a48f-28e1fed8c431" />

> Her şey sorunsuz çalışıyorsa GitHub'a gönderme adımına geçebilirsin.

---

# Adım 5 — GitHub'a Gönderme

## Yeni Repo Oluştur

[github.com](https://github.com) adresine giriş yap ve yeni bir depo oluştur.

> **Dikkat:** Repo oluştururken README, .gitignore veya lisans dosyalarını **ekleme** — bunları elle yapıyoruz.

## .gitignore Dosyası Oluştur

Ana proje klasöründe `.gitignore` adında bir dosya açıp şunları ekle:

```
node_modules
.env
dist
__pycache__
```

<img width="636" height="117" alt="create gitignore" src="https://github.com/user-attachments/assets/8682cbee-cc3c-46d0-b762-d3d49ea45582" />

## Git Kimliğini Tanımla

```bash
git config --global user.email "kek@example.com"
```

<img width="589" height="85" alt="set username chuks for git" src="https://github.com/user-attachments/assets/bdcff862-1adf-4605-b91b-c740e916ef33" />

```bash
git config --global user.name "anyname"
```

E-posta ve kullanıcı adı ne yazarsan yaz, çalışır.

## İlk Commit'i Oluştur

```bash
git init
git add .
git commit -m "i am doing my best kek"
```

<img width="529" height="268" alt="make commit changes final" src="https://github.com/user-attachments/assets/915c56af-b876-40e3-a3d2-1f8865f877ee" />

Commit mesajını istediğin gibi değiştirebilirsin.

## GitHub'a Push Et

Aşağıdaki komutlarda URL'yi kendi repo adresinle değiştir:

```bash
git remote add origin https://github.com/YOUR_USERNAME/repositoryname.git
git branch -M main
git push -u origin main
```

<img width="712" height="81" alt="push to github" src="https://github.com/user-attachments/assets/3631d3ee-70b4-4894-864c-18cd46155c2d" />

Kullanıcı adın ve şifren istenecek. Şifre olarak **GitHub Personal Access Token** kullanman gerekiyor.

### Personal Access Token Nasıl Oluşturulur?

1. GitHub → **Settings** → **Developer settings** → **Personal access tokens**
2. **Tokens (classic)** seçeneğine tıkla
3. Token adı olarak `vercel` yaz
4. Süre sınırı olarak **No expiration** seç
5. Yalnızca **repo** iznini işaretle
6. Sayfanın altından **Generate token**'a bas
7. Üretilen tokeni kopyalayıp terminale şifre olarak yapıştır

<img width="1847" height="751" alt="pat" src="https://github.com/user-attachments/assets/7f6f2e8c-1c4b-4c46-ac22-b6fb6645013f" />

---

# Adım 6 — Vercel'e Deploy Et

## Projeyi Yayınla

1. [vercel.com](https://vercel.com) adresine git ve GitHub hesabınla giriş yap
2. **Add New → Project** yolunu izle
3. Listelenen repolar arasından projenizi seç ve **Import** et

<img width="878" height="407" alt="image" src="https://github.com/user-attachments/assets/744ca396-951a-4790-981a-49ae0083af76" />

4. **Root Directory** alanında **Edit** seçeneğine tıkla ve `frontend` klasörünü seç

<img width="782" height="418" alt="edit and deploy on vercel" src="https://github.com/user-attachments/assets/34dd4e0b-5716-499d-89d2-d95e91dd5e68" />

5. **Environment Variables** kısmını aç:
   - Key: `VITE_CONTRACT_ADDRESS`
   - Value: daha önce kopyaladığın sözleşme adresi
6. **Deploy** butonuna bas

## Projeyi Herkese Açık Hale Getir

1. Vercel kontrol panelinde yeni deploy edilmiş projeye git
2. Üç nokta menüsünden **Settings**'e gir

<img width="1800" height="750" alt="damn" src="https://github.com/user-attachments/assets/b6d5bf46-5518-4ea4-afbf-0c90d1751a5b" />

3. **Deployment Protection** bölümüne geç
4. **Vercel Authentication** seçeneğini kapat ve kaydet

Artık projen herkesle paylaşılabilir durumda! 🎉

<img width="1708" height="720" alt="h,mm" src="https://github.com/user-attachments/assets/963c4709-2f68-465c-8be7-50ceb6c9e75a" />
