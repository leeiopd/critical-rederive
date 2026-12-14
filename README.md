# critical-rederive

코드베이스를 정답이 아닌 증거로 보고 학습하는 Claude Code 스킬입니다. 소크라테스식 학습, 근거 기반 코드 리뷰, 아키텍처 재구성, 엔지니어링 개선 코칭을 담았습니다.

## 설치

Claude Code 플러그인으로 설치:

```
/plugin marketplace add leeiopd/critical-rederive
/plugin install critical-rederive@critical-rederive
```

실행은 `/critical-rederive:critical-rederive <mode> <대상>`입니다.

개인 스킬로 복사해 `/critical-rederive`로 쓰려면:

```
git clone https://github.com/leeiopd/critical-rederive
cp -R critical-rederive/skills/critical-rederive ~/.claude/skills/
```

두 방법 중 하나만 쓰세요. 비공개 저장소이면 `gh auth login`으로 접근 권한이 있는 계정에 로그인되어 있어야 합니다.

## 사용법·구성·출처

[skills/critical-rederive/README.md](skills/critical-rederive/README.md)를 보세요. Rederive(MIT, Eric Zou)를 참고해 작성했고, 원본 라이선스 전문과 차이점은 그 문서에 있습니다.

## 라이선스

MIT. 이 저장소의 라이선스는 [LICENSE](LICENSE)에, 원본 Rederive의 MIT 고지는 [NOTICE](NOTICE)에 있습니다.
