# PM Review Studio — 기획서 AI 리뷰 도구

기획서를 붙여넣으면 AI가 논리 구조, 실현 가능성, 핵심 요약, 개선안을 한 번에 분석해줍니다.

## API 키 입력 방법

### 1. API 키 없이 시작 (데모 모드)
API 키 없이도 바로 사용할 수 있습니다. 샘플 기획서로 Mock 응답을 통해 모든 기능을 체험할 수 있습니다.

### 2. Claude API 키 연결

1. [Anthropic Console](https://console.anthropic.com/)에서 API 키를 발급받습니다.
2. `index.html`을 브라우저에서 열고, 우측 상단 **API 설정** 버튼을 클릭합니다.
3. **Claude** 카드를 선택하고, `sk-ant-api03-...` 형식의 API 키를 입력합니다.
4. **저장** 버튼을 누르면 브라우저에 저장됩니다.

### 3. Gemini API 키 연결

1. [Google AI Studio](https://aistudio.google.com/app/apikey)에서 API 키를 발급받습니다.
2. **API 설정** 버튼 → **Gemini** 카드 선택 → `AIzaSy...` 형식의 키 입력 → **저장**.

> **보안 안내:** API 키는 브라우저의 `localStorage`에만 저장되며, 외부 서버로 전송되지 않습니다.

## 사용 방법

1. 기획서를 텍스트로 붙여넣거나 `.txt` / `.docx` 파일을 업로드합니다.
2. **AI 리뷰 실행** 버튼을 클릭합니다.
3. 분석 완료 후 탭을 전환하며 4가지 결과를 확인합니다.
4. **복사** 또는 **PDF 저장** 버튼으로 결과를 내보낼 수 있습니다.

## GitHub Pages 배포

```bash
git init
git add .
git commit -m "initial commit"
git branch -M main
git remote add origin https://github.com/<username>/<repo>.git
git push -u origin main
```

Settings → Pages → Source: `main` 브랜치 루트로 설정하면 배포됩니다.
`.nojekyll` 파일이 포함되어 있어 별도 빌드 설정 없이 바로 동작합니다.
