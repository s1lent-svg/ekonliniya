# ЭконЛиния — Android-ready проект

В этой редакции нет регистрации и нет ИИ-помощника. Приложение содержит:
- раздел «Темы» с краткими конспектами;
- раздел «Тестирование» с выбором тем и разбором ответов;
- раздел «Профиль» со статистикой и историей тестов без регистрации;
- светлую и тёмную темы.

История тестов сохраняется локально на устройстве через localStorage.

## Запуск веб-версии
Требуется Node.js 20+:
```bash
npm install
npm run dev
```
Сборка веб-версии:
```bash
npm run build
```

## Получение APK
Для APK необходимы Android Studio, Android SDK и JDK:
```bash
npm install
npm run build
npx cap add android
npx cap sync android
npx cap open android
```
В Android Studio выбери **Build → Build Bundle(s) / APK(s) → Build APK(s)**.
Готовый APK Android Studio сохранит в папке `android/app/build/outputs/apk/`.

## Важно
Этот архив — исходный проект, подготовленный для упаковки в Android. Сам APK в этой среде собрать не удалось: здесь не установлен Android SDK и Gradle, а установка Android-инструментов недоступна. Поэтому архив не следует считать готовым APK-файлом.
