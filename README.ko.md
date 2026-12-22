<div align="center">

<img src="assets/icon.png" width="108" alt="Keybox" />

# Keybox

**macOS 메뉴바 LLM API 키 잔액 모니터링 & SSH 서버 관리 앱 (100% 로컬 암호화 · Apple 공증 완료)**

[English](README.md) · [简体中文](README.zh-CN.md) · [日本語](README.ja.md) · [한국어](README.ko.md)

[![Website](https://img.shields.io/badge/공식%20사이트-keybox.isdou.app-18181b)](https://keybox.isdou.app/ko/)
[![Release](https://img.shields.io/github/v/release/isdou/keybox?label=최신%20버전&color=18181b)](https://github.com/isdou/keybox/releases/latest)

</div>

---

## 주요 기능

- **전역 `⌥K` 빠른 검색**: 어느 앱에서나 API 키와 SSH 서버를 동시에 검색하고 Enter로 즉시 복사.
- **실시간 다중 모델 잔액 모니터링**: DeepSeek, OpenRouter, Volcengine Ark, SiliconFlow, Moonshot 및 릴레이 잔액을 자동 확인하고 저잔액 시 macOS 알림 전송. Gemini / OpenAI / Claude / Zhipu GLM 연결 확인 및 수동 예산 지원.
- **SSH 서버 통합 관리**: 호스트, 포트, 비밀번호, 개인 키, ProxyJump를 암호화 보관하고 클릭 한 번으로 macOS 터미널 연결(비밀번호 자동 복사).
- **동의 기반 로컬 자격 증명 스캔**: 허용한 소스(셸 환경변수, `~/.claude`, `~/.codex`, `~/.gemini`, `~/.ssh/config`, 지정 `.env`)만 읽기 전용으로 스캔해 중복 없이 가져오기.
- **원클릭 스크린샷 블러 (`⌘⇧H`)**: 메인 창과 메뉴바 팝오버에서 이름·잔액·키·서버 IP를 즉시 블러 처리.
- **100% 로컬 AES-256-GCM 암호화**: 클라우드 계정 없음, 앱 내부 텔레메트리 없음.

## 설치 방법 (Apple Silicon & Intel Universal)

공식 사이트 **[keybox.isdou.app/ko/](https://keybox.isdou.app/ko/)** 또는 Homebrew로 설치할 수 있습니다:

```bash
brew install --cask isdou/tap/keybox
```
