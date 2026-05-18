# Claude Code 커스텀 슬래시 명령 모음

팀원이 아래 파일을 `~/.claude/commands/` 폴더에 복사하면 Claude Code에서 슬래시 명령으로 바로 사용 가능합니다.

## 명령 목록

### /build-demo
앱 폴더를 발표용 데모로 변환합니다.
- 음성 안내(ElevenLabs) + 슬라이드 + GitHub Pages 배포까지 자동화
- 자세한 내용: [데모 만들기 가이드 노션 페이지](https://www.notion.so/3648b8553f7f81b59dadf08a0227d486)

## 설치 방법

```bash
# 원하는 명령 파일을 ~/.claude/commands/ 에 복사
cp commands/build-demo.md ~/.claude/commands/
```

또는 전체 한 번에:
```bash
git clone https://github.com/gounpark/claude-skills.git
cp claude-skills/commands/*.md ~/.claude/commands/
```

