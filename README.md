# 🧩 BJCORD Safari Extension

<p align="center">
  <img src="https://img.shields.io/badge/platform-Safari-blue?logo=safari" alt="Safari Badge">
</p>

---

## 📦 Original Project

> **Base Repository:**  
> [BaekjoonCord/BJCORD-extension](https://github.com/BaekjoonCord/BJCORD-extension)

이 프로젝트는 기존 **Chrome Extension**을 Safari용으로 변환한 버전입니다.

---

## ⚙️ Conversion Process

### 1️⃣ Convert Chrome Extension → Safari Extension

`Google Chrome` 확장을 `Safari Web Extension`으로 변환하기 위해 다음 명령어를 실행했습니다:

```bash
xcrun safari-web-extension-converter \
    --app-name "BaekjoonCord" \
    --bundle-identifier dev.dhoon.bjcord \
    --copy-resources \
    "/Users/master/Library/Application Support/Google/Chrome/Default/Extensions/ichhnkdadkmehpahpbdgcoeccfahgpdk/2.0.3_0"
```

---

### 2️⃣ Xcode 프로젝트 설정 수정

Safari 변환 후 Xcode에서 다음 항목을 수정했습니다:

- **App Category**  
- **Display Name**  
- **Version**  
- **Product Name**

또한, **Application Signing** 관련 설정을 추가했습니다  
(Developer 계정 서명 필요).

---

### 3️⃣ 코드 수정 (Safari 호환성)

`content.js` 및 `background.js`에서  
`browser` 객체 감지 로직을 Safari에 맞게 수정했습니다:

```js
// ✅ Before
globalThis.browser?.runtime?.id ? globalThis.browser : globalThis.chrome

// ✅ After
globalThis.browser?.runtime ? globalThis.browser : globalThis.chrome
```

---
