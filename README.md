# React Native Lab 2: İnteraktif Yapılacaklar Listesi

Öğrenci No / Ad Soyad: <BURAYA NUMARANIZ VE ADINIZI YAZIN>

## Proje Hakkında
Bu proje, Expo ile oluşturulmuş basit bir yapılacaklar listesi (Todo) uygulamasıdır. Kullanıcılar görev ekleyebilir, listeleyebilir ve bir göreve basarak silebilir. Uygulama `FlatList`, `Pressable`, `useState` ve `KeyboardAvoidingView` gibi temel React Native kavramlarını uygular.

## Başlangıç

1) Bağımlılıkları yükleyin:

```bash
cd TodoApp
npm install
```

2) Geliştirme sunucusunu başlatın:

```bash
npm start
# veya
npx expo start
```

3) Expo Go uygulamasıyla QR kodu tarayın veya emulator/simulator ile çalıştırın.

## Komutlar

- `npm start`: Metro bundler'ı başlatır (Expo).
- `npm run android`: Android emülatörde/cihazda çalıştırır.
- `npm run ios`: iOS simülatörde/cihazda çalıştırır (macOS gerektirir).
- `npm run web`: Web üzerinde başlatır (deneysel).

## Proje Yapısı

```
TodoApp/
├─ App.js
├─ app.json
├─ babel.config.js
├─ assets/
│  └─ screenshots/   # ekran görüntüleri buraya
├─ components/
│  └─ TodoItem.js
├─ package.json
└─ README.md
```

## Ekran Görüntüleri
`assets/screenshots` klasörüne ekran görüntülerinizi ekleyin ve aşağıdaki gibi referans verin. İsimleri örnekledim; kendi dosya adlarınıza göre düzenleyin.

```md
### Bölüm 1
![Part 1](assets/screenshots/part1.png)

### Bölüm 2
![Part 2](assets/screenshots/part2.png)

### Bölüm 3
![Part 3](assets/screenshots/part3.png)

### Bölüm 4
![Part 4](assets/screenshots/part4.png)

### Bölüm 5
![Part 5](assets/screenshots/part5.png)
```

## Git ve Teslim

1) Repo'yu başlatın ve ilk commit'i yapın:

```bash
git init
git add .
git commit -m "init: Initial project setup"
```

2) Bölüm bazlı commit'ler yapın:

```bash
git add .
git commit -m "feat(part1): Set up basic app layout and styling"

git add .
git commit -m "feat(part2): Add controlled text input and state for tasks"

git add .
git commit -m "feat(part3): Display task list with FlatList and TodoItem"

git add .
git commit -m "feat(part4): Add delete functionality on task press"

git add .
git commit -m \"chore(part 5): Add keyboard handling with dismiss and KeyboardAvoidingView\"
```

3) GitHub repository oluşturun ve push edin (örnek):

```bash
git branch -M main
git remote add origin https://github.com/<kullanici-adiniz>/TodoApp.git
git push -u origin main
```

4) Aşağıdaki kullanıcıyı collaborator olarak ekleyin:

- E-posta: daghighi1376@gmail.com
- Kullanıcı adı: alidaghighi

GitHub Web arayüzü üzerinden: Repository > Settings > Collaborators & teams (veya Access) > Add people > e-posta veya kullanıcı adıyla ekleyin.

## Notlar
- `KeyboardAvoidingView` kullanıldığında, özellikle Android/iOS düzenleri arasında küçük farklar olabilir. `behavior` ve `flex` değerlerini ihtiyaç duyarsanız ayarlayın.
- `react-native-safe-area-context` güvenli alanlar için kullanılır; iOS çentik ve home indicator bölgeleri için faydalıdır.


