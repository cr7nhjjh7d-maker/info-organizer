# push 직전 상태 (저장소를 만든 뒤 이 3줄이면 공개)

`info-organizer` 저장소는 2026-12-16 기준 아직 없다. 아래는 공개 직전까지 해 둔 상태다.

- 이 폴더는 `main` 브랜치에 커밋 1개가 있는 로컬 git 저장소다.
- 커밋 작성자는 익명(`Info Organizer <noreply@users.noreply.github.com>`) — 개인정보 없음.
- 내용은 `dist/info-organizer/` 빌드 그대로 + 공개용 `README.md`.

## 공개하려면

```bash
cd work/info-organizer/push-ready
gh repo create info-organizer --public --source=. --remote=origin --push
# 그다음 GitHub 웹에서 Settings → Pages → Deploy from a branch → main / (root)
# → https://cr7nhjjh7d-maker.github.io/info-organizer/
```

공개 저장소 생성은 되돌리기 어려운 일이라 이 작업에서는 하지 않았다.
백업 번들: `../info-organizer-main.bundle` (`git clone info-organizer-main.bundle info-organizer` 로 복원).
