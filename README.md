# 🧑‍🦲 대머지터리 _(대머리 + 리포지터리)_

> **나는 대머리 아저씨들을 믿는다.**
> 머리카락이 빠진 자리에 통찰이 자란다.
> 나는 프롬프트를 갈고닦지 않는다. 대머리 아저씨를 갈고닦은 사람들의 결과물을 가져다 쓸 뿐이다.

---

## 이게 뭔데

한참을 AI agent 잘 쓰는 법을 연구해봤는데, 결론은 이거였다.

> **내가 AI를 잘 쓰는 것  <  대머리 아저씨가 잘 만들어 둔 걸 가져다 쓰는 것**

수십 년 엔지니어링 내공이 응축된 사람들의 스킬/레포를 가져와 쓰는 게,
혼자 끙끙대며 프롬프트 튜닝하는 것보다 압도적으로 효과가 좋다는 걸 확인했다.

그래서 이 레포는 **존경하는 (대체로) 대머리 아저씨들을 계속 팔로업하는 허브**다.

- 그들의 스킬을 **submodule로 박아 두고** 업스트림 변경을 계속 추적하고 (`vendor/`)
- 마음에 드는 걸 **복사·개조해서 나만의 스킬**로 발전시킨다 (`skills/`)

---

## 🏆 대머리 명예의 전당 (Hall of Fame)

### Matt Pocock — [`mattpocock/skills`](https://github.com/mattpocock/skills)

Claude Code용 스킬 모음. 작고, 갈아끼우기 쉽고, 조합 가능. → 이 레포 `vendor/mattpocock-skills/` (submodule)

| 카테고리 | 스킬 |
|---|---|
| **engineering** | `tdd`, `prototype`, `diagnosing-bugs`, `domain-modeling`, `codebase-design`, `improve-codebase-architecture`, `implement`, `resolving-merge-conflicts`, `to-prd`, `to-issues`, `triage`, `grill-with-docs`, `ask-matt`, `setup-matt-pocock-skills` |
| **productivity** | `grill-me`, `grilling`, `handoff`, `teach`, `writing-great-skills` |
| **misc** | `git-guardrails-claude-code`, `setup-pre-commit`, `scaffold-exercises`, `migrate-to-shoehorn` |
| **personal** | `edit-article`, `obsidian-vault` |
| **in-progress** | `review`, `wizard`, `loop-me`, `decision-mapping`, `writing-*` |

### Andrej Karpathy — [`@karpathy`](https://github.com/karpathy)

스킬 레포는 아니지만, LLM을 바닥부터 이해하게 해주는 교과서 같은 레포들. 영감/학습용으로 팔로업.

- [`nanochat`](https://github.com/karpathy/nanochat) — 100달러로 만드는 풀스택 ChatGPT
- [`nanoGPT`](https://github.com/karpathy/nanoGPT) — 가장 단순한 GPT 학습 레포
- [`llm.c`](https://github.com/karpathy/llm.c) — 순수 C/CUDA LLM 학습
- [`micrograd`](https://github.com/karpathy/micrograd) — 한 줌짜리 autograd 엔진
- [`LLM101n`](https://github.com/karpathy/LLM101n) — LLM 풀스택 강의 (진행 중)

> 새 아저씨를 모시는 법은 [FOLLOW.md](FOLLOW.md) 참고.

---

## 🛠️ 쓰는 법

### 0. 클론할 때 (submodule 포함)
```bash
git clone --recurse-submodules <this-repo-url>
# 이미 클론했다면
git submodule update --init --recursive
```

### (a) 업스트림 따라가기 — 아저씨가 업데이트하면 같이 최신화
```bash
git submodule update --remote vendor/mattpocock-skills
git add vendor/mattpocock-skills && git commit -m "chore: bump mattpocock/skills"
```

### (b) 원본 그대로 쓰기 — Claude Code가 인식하게 심볼릭 링크
```bash
ln -s "$(pwd)/vendor/mattpocock-skills/skills/engineering/tdd" ~/.claude/skills/tdd
```

### (c) 나만의 스킬로 개조하기 — 복사 후 마음대로 수정
```bash
cp -r vendor/mattpocock-skills/skills/engineering/tdd skills/my-tdd
# 이제 skills/my-tdd 를 입맛대로 고친다. vendor/ 원본은 절대 건드리지 않는다.
```

자세한 개조 워크플로는 [skills/README.md](skills/README.md) 참고.

---

## 📁 구조

```
대머지터리/
├── README.md                  # 지금 보고 있는 이 파일
├── FOLLOW.md                  # 새 대머리 아저씨 추가하는 법
├── vendor/                    # 원본 (submodule, 직접 수정 금지)
│   └── mattpocock-skills/     # github.com/mattpocock/skills
└── skills/                    # 내가 복사·개조한 나만의 스킬
```

원칙: **`vendor/`는 성역이다. 내 손때는 `skills/`에만 묻힌다.**
