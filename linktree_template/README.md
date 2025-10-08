# Linktree-style GitHub Pages 템플릿 (초간단)
이 템플릿은 **메인 이미지 → 클릭 → 링크 페이지(아이콘 5개)** 구조의 초간단 랜딩페이지입니다.
초보자도 GitHub Pages에 바로 올릴 수 있도록 구성했습니다.

## 포함된 파일
- index.html — 메인 이미지(클릭 시 links.html로 이동)
- links.html — 아이콘 5개(Instagram, Email, YouTube, Spotify, Apple Music)
- assets/
  - main-image.svg (대체 가능한 메인 이미지)
  - icons/*.svg (5개 아이콘)
  - style.css (공용 스타일)

## 사용 방법 (웹 UI로 빠르게 배포)
1. GitHub 계정에 로그인합니다. (없다면 가입)
2. 새 Repository를 만듭니다.
   - 이름을 `username.github.io` 로 하면 자동으로 https://username.github.io 로 배포됩니다.
   - 아니면 일반 이름으로 만들고 Settings → Pages에서 브랜치와 폴더를 선택해 배포합니다.
3. 생성한 Repository로 들어가 `Add file` → `Upload files` 클릭.
4. ZIP 파일 또는 폴더 안의 모든 파일을 드래그해서 업로드한 뒤 Commit changes 합니다.
5. (만약 `username.github.io`로 만들었다면) 잠시 기다리면 사이트가 올라옵니다.
   - 주소 예: https://your-username.github.io
6. `links.html` 파일을 열어 아래 부분의 href 값을 본인 계정으로 수정하세요:
   - Instagram: `https://instagram.com/your_instagram`
   - Email: `mailto:your@email.com`
   - YouTube: `https://youtube.com/@yourchannel`
   - Spotify: `https://open.spotify.com/artist/yourid`
   - Apple Music: `https://music.apple.com/artist/yourid`
7. 메인 이미지를 바꾸려면 `assets/main-image.svg`를 본인 이미지 파일로 교체하세요.
   - JPEG/PNG 등을 쓰려면 파일 이름을 `assets/main-image.jpg` 로 바꾸고 `index.html`의 img src를 수정하세요.

## 사용 방법 (Git CLI)
```bash
# 로컬에 복제
git clone https://github.com/your-username/your-repo.git
cd your-repo

# 파일 추가 (여기선 이미 템플릿을 복사했다고 가정)
git add .
git commit -m "Add landing + links template"
git push origin main
```

## 로컬에서 미리보기
간단히 로컬 서버로 확인할 수 있습니다:
```bash
python -m http.server 8000
# 브라우저에서 http://localhost:8000 로 접속
```

## 커스터마이징 팁
- 아이콘을 변경하거나 추가하려면 `assets/icons/` 폴더에 SVG를 넣고 `links.html`에 `<a>` 블록을 복사해 붙여넣으세요.
- 버튼 색상, 배경, 크기 등은 `assets/style.css`를 편집하세요.
- 더 세련된 애니메이션을 추가하고 싶다면 `links.html`에 작게 JS를 넣으면 됩니다.

---

문제 생기면 내가 직접 도와줄게요 — GitHub 업로드 과정(혹은 오류 메시지)이 나오면 그 내용을 그대로 붙여넣어줘요.
