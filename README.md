# Kok Input Decorator 🎨
<div align="left">
  <img src="https://img.shields.io/badge/version-1.0.0-orange.svg" alt="Version">
  <img src="https://img.shields.io/badge/license-MIT-green.svg" alt="License">
  <img src="https://img.shields.io/badge/language-JavaScript-yellow.svg" alt="Language">
</div>

<br>

> **HTML5 데이터 속성만으로 완성하는 스마트한 입력 폼 UI.**
> 별도의 JS 로직 작성 없이 `data-*` 속성 정의만으로 시각적 피드백과 유효성 검증 상태를 즉시 반영하는 초경량 데코레이터 라이브러리입니다.

![2026-03-112 55 02-ezgif com-video-to-gif-converter](https://github.com/user-attachments/assets/efe23df4-4385-49d9-98af-bcfa831c26f5)
<img width="800" height="502" alt="스크린샷 2026-03-11 오후 2 55 40" src="https://github.com/user-attachments/assets/eee5d131-3647-48c8-8ceb-d420957a794e" />


<br>
<br>

## ⚡ Quick Start
별도의 빌드 과정 없이 CDN을 통해 즉시 시작하세요.
```html
<link rel="stylesheet" href="https://cdn.jsdelivr.net/gh/Arma75/kok-input-decorator@main/kok-input-decorator.css">
<script src="https://cdn.jsdelivr.net/gh/Arma75/kok-input-decorator@main/kok-input-decorator.js"></script>

<article class="kok-input-group"
            data-layout="vertical"
            data-required="true"
            data-type="int"
            data-valid-regexp="/[0-9]{10}/g">
    <label class="kok-input-label" data-required-text="필수" data-required-type="badge">좋아하는 숫자</label>
    <input type="text" class="kok-input-field" placeholder="좋아하는 숫자를 입력해주세요" required>
    <span class="kok-input-field-required-msg">좋아하는 숫자는 필수 입력 값입니다.</span>
    <span class="kok-input-field-danger-msg">좋아하는 숫자는 숫자만 입력해야합니다.</span>
    <span class="kok-input-field-warning-msg">좋아하는 숫자는 숫자 10자 이상으로 입력하면 좋습니다.</span>
    <span class="kok-input-field-success-msg">좋아하는 숫자를 잘 입력하셨네요.</span>
</article>

<script>
    new KokInputDecorator().init(); 
</script>
```

<br>
<br>

## ✨ Key Features
* **Vanilla JavaScript**: 100% 순수 자바스크립트로 구현되어 가볍고 빠릅니다.
* **Attribute-Driven**: JavaScript 코드 한 줄 적지 않고 HTML `data-*` 속성만으로 검증 로직과 UI 상태를 정의합니다.
* **Auto Binding Message**: 각 상태에 맞는 메시지 요소(`-msg`)를 자동으로 감지하여 시각적 피드백을 제공합니다.

<br>
<br>

## 💡 Configuration
| 속성 | 설명 | 비고 |
| --- | --- | --- |
| `data-type` | 내장 필터 타입 적용 | `int`, `email`, `korean`, `date` 등 |
| `data-regexp` | 강한 검증(Danger)용 커스텀 정규식 | `/^[0-9]+$/` 형태 |
| `data-valid-type` | 약한 검증(Warning)용 내장 타입 | 형식은 맞으나 보완이 필요할 때 |
| `data-valid-regexp` | 약한 검증(Warning)용 커스텀 정규식 | 예: 비밀번호 길이 권장 사항 등 |

<br>
<br>

## 💡 Advanced Usage
* **날짜(YYYY-MM-DD) 입력**
```html
<article class="kok-input-group" data-layout="vertical" data-type="date">
    <label class="kok-input-label">출시일 (YYYY-MM-DD)</label>
    <input type="text" class="kok-input-field" placeholder="2026-03-10">
    <span class="kok-input-field-danger-msg">날짜 형식(YYYY-MM-DD)을 맞춰주세요.</span>
    <span class="kok-input-field-success-msg">좋은 날짜입니다.</span>
</article>
```

* **변수 입력**
```html
<article class="kok-input-group" data-layout="horizontal" data-type="variable">
    <label class="kok-input-label">변수명</label>
    <input type="text" class="kok-input-field" placeholder="숫자, 영문, 언더바만 입력 가능">
    <span class="kok-input-field-danger-msg">변수명이 올바르지 않습니다.</span>
</article>
```

<br>
<br>

## 📝 License
This project is licensed under the MIT License.
