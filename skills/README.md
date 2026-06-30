# skills/ — 나만의 개조 스킬

`vendor/`의 원본 스킬을 골라 복사·개조한 것들이 여기 쌓인다.
아직 비어 있다. 첫 개조를 기다리는 중.

## 개조 워크플로

1. **고른다** — `vendor/mattpocock-skills/skills/` 에서 마음에 드는 스킬을 찾는다.
2. **복사한다** — `skills/` 로 가져온다. 이름은 내 것임을 알 수 있게 짓는다.
   ```bash
   cp -r vendor/mattpocock-skills/skills/engineering/tdd skills/my-tdd
   ```
3. **개조한다** — `SKILL.md`의 트리거/지시문을 내 워크플로에 맞게 고친다.
4. **활성화한다** — Claude Code가 인식하도록 `~/.claude/skills/` 로 심볼릭 링크한다.
   ```bash
   ln -s "$(pwd)/skills/my-tdd" ~/.claude/skills/my-tdd
   ```

## 원칙

- **`vendor/`는 절대 수정하지 않는다.** 업스트림을 깨끗이 추적하기 위함. 개조는 무조건 여기 `skills/`에서.
- 원본이 어디서 왔는지 각 스킬 폴더에 한 줄 남겨두면 나중에 업스트림 변경과 비교하기 좋다.
  예: `<!-- adapted from mattpocock/skills:engineering/tdd -->`
