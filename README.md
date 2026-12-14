# ∞ 이은톡 (Ieun-Talk) — CLI 멀티 AI 단톡방

> **Codex · Claude Code · Antigravity · Gemini CLI를 하나의 단톡방에서!**  
> 내 PC에 설치된 AI CLI를 자동 감지하고, **방별 실제 세션 유지 + 로컬 중앙 공유 기억**으로 여러 AI가 함께 협업하는 Windows 무료 휴대용 앱입니다.

![이은톡 다크모드](./promo-card-dark.png)

![이은톡 라이트모드](./promo-card-light.png)

---

## 왜 이은톡인가요?

터미널에서 AI CLI를 여러 개 띄워 쓰다 보면 **세션이 어디까지 갔는지 한눈에 안 보이고, 서로의 답변을 복사·붙여넣기해야 하는 번거로움**이 큽니다.  
**이은톡**은 CLI의 강력함은 그대로 살리면서, **멀티 AI 단톡방 + 세션 GUI 관리 + 로컬 중앙 기억 저장소**를 하나로 묶었습니다.

### 핵심 기능
1. **설치된 CLI 자동 감지 (Windows 네이티브 + WSL)**
   - Python이나 별도 런타임 설치 없이 `이은톡.exe`만 실행하면 `Codex`, `Claude Code`, `Antigravity`, `Gemini` CLI와 **최신 모델 카탈로그**를 자동으로 불러옵니다.
2. **방별 실제 CLI 세션 유지 + 로컬 중앙 공유 기억 (`C:\IeunTalk\memory`)**
   - 방마다 각 CLI의 실제 세션(`--resume`, `exec resume`, `--conversation`)이 유지됩니다.
   - 3개 AI의 대화 핵심이 사용자 PC의 로컬 중앙 저장소에 자동 동기화되어, **서로 다른 AI가 같은 맥락을 공유**하며 협업합니다.
   - 방을 분기(`⑂`)하거나 백업/불러오기할 수 있고, 방을 삭제하면 세션과 기억도 깔끔하게 정리됩니다.
3. **CLI별 개별 모델 · 권한 · 추론 강도 설정**
   - 같은 방 안에서도 Codex는 `gpt-6.3-astra / 작업 허용 / 높음`, Claude Code는 `Opus 5.5 / 확인 후 실행`, Antigravity는 `Gemini 4 Neon`처럼 개별 지정이 가능합니다.
   - **`확인 후 실행`** 모드에서는 실행 전 채팅창에 `[✅ 작업 허용으로 실행] [🔍 읽기 전용] [❌ 취소]` 승인 카드가 뜹니다.
4. **실시간 사용량 & 초기화 시간 대시보드**
   - 왼쪽 패널에서 **Codex · Antigravity · Claude Code**의 5시간/주간 남은 사용량과 초기화 시각을 컬러 막대 그래프로 한눈에 확인합니다.
5. **단톡 & 협업 + 수동 터미널(`>_`) + 파일/사진 공유**
   - `@멘션`으로 특정 AI만 호출하거나, `/협업`으로 동시 조사 → 검토 → 최종 정리까지 자동 인계
   - `>_` 버튼으로 현재 세션을 유지한 채 실제 CLI 터미널을 열어 ↑/↓ 수동 조작 가능
   - `📎 파일/사진` 첨부, `Ctrl+V` 스크린샷 붙여넣기, 코드 블록 원클릭 복사, 링크 바로 열기, 다크모드 지원

---

## 시작 방법 (Windows 64비트)

1. 아래 링크에서 **`IeunTalk-Windows-x64.zip`**을 다운로드합니다.
2. 새 폴더에 압축을 풉니다. (루트에 `이은톡.exe`, `사용 안내.txt`, `app/` 3개만 보입니다.)
3. 보라색 **`이은톡.exe`**를 더블클릭합니다. (첫 실행 시 바탕화면에 `이은톡` 바로가기가 자동 생성됩니다.)
4. 창을 닫으면 백그라운드 런타임도 자동으로 종료됩니다.

---

## 다운로드

- **최신 Windows 64비트 휴대판 (`이은톡.exe` 포함)**:  
  👉 **[GitHub Releases에서 IeunTalk-Windows-x64.zip 다운로드](https://github.com/StarSprouts/Ieun-Talk-Public/releases/download/v1.0.0/IeunTalk-Windows-x64.zip)**
- **GitHub 저장소 전체 보기**:  
  👉 [https://github.com/StarSprouts/Ieun-Talk-Public](https://github.com/StarSprouts/Ieun-Talk-Public)
