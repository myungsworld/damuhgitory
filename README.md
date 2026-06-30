# 🧑‍🦲 대머지터리 _(대머리 + 리포지터리)_

> **나는 대머리 아저씨들을 믿는다.**
> 머리카락이 빠진 자리에 통찰이 자란다.
> 나는 프롬프트를 갈고닦지 않는다. 대머리 아저씨를 갈고닦은 사람들의 결과물을 가져다 쓸 뿐이다.

---

## 이게 뭔데

한참을 AI agent 잘 쓰는 법을 연구해봤는데, 결론은 이거였다.

> **내가 AI를 잘 쓰는 것  <  대머리 아저씨가 잘 만들어 둔 걸 가져다 쓰는 것**

머리카락에 갈 영양을 전부 두뇌로 돌린 사람들이 있다. 수십 년 내공이 모낭 대신 코드로 솟아난 사람들.
혼자 프롬프트를 배배 꼬는 것보다, 이미 두피까지 닦아 광을 내둔 그들의 결과물을 가져다 쓰는 게 압도적으로 빠르다.

그래서 이 레포는 **존경하는 (대체로) 대머리 아저씨들을 평생 팔로업하는 신전**이다.

- 그들의 스킬을 **submodule로 두피에 이식해 두고**, 윗물이 맑아지면 같이 윤기를 받고 (`vendor/`)
- 마음에 드는 걸 **복사·개조해 내 머리에 맞게 빛내는** 나만의 스킬로 기른다 (`skills/`)

> 머리는 비울수록 채워진다. 우리는 그 빈자리를 믿는다.

---

## 🏆 대머리 명예의 전당 (Hall of Fame)

> 두피로 빛을 내는 분들만 모십니다. 한 분 한 분이 등대다.

### Matt Pocock — [`mattpocock/skills`](https://github.com/mattpocock/skills)

Claude Code용 스킬 모음. 작고, 갈아끼우기 쉽고, 조합 가능. 군더더기 없는 게 꼭 그분 정수리 같다. → 이 레포 `vendor/mattpocock-skills/` (submodule)

| 카테고리 | 스킬 |
|---|---|
| **engineering** | `tdd`, `prototype`, `diagnosing-bugs`, `domain-modeling`, `codebase-design`, `improve-codebase-architecture`, `implement`, `resolving-merge-conflicts`, `to-prd`, `to-issues`, `triage`, `grill-with-docs`, `ask-matt`, `setup-matt-pocock-skills` |
| **productivity** | `grill-me`, `grilling`, `handoff`, `teach`, `writing-great-skills` |
| **misc** | `git-guardrails-claude-code`, `setup-pre-commit`, `scaffold-exercises`, `migrate-to-shoehorn` |
| **personal** | `edit-article`, `obsidian-vault` |
| **in-progress** | `review`, `wizard`, `loop-me`, `decision-mapping`, `writing-*` |

### Ilya Sutskever — [`@ilyasut`](https://x.com/ilyasut) · [SSI](https://ssi.inc)

명예의 전당의 **정수(精髓)이자 정수리**. 두피 반사율로 치면 만점이다.
코드 레포로 따라가는 분이 아니라, 그 머릿속(에 가까운 표면)에서 나온 통찰을 우러러보는 분.

- **AlexNet** (2012) — 딥러닝 시대를 연 그 논문. 머리는 이때부터 가벼워지기 시작했다(추정).
- **Seq2Seq** (2014) — 시퀀스 학습의 원형.
- [그의 추천 논문 ~30편](https://x.com/ilyasut) — "이거 다 읽으면 AI의 90%를 안다"던 전설의 리스트.
- **SSI (Safe Superintelligence)** — 지금 머리를 비우고 초지능 안전에만 올인 중. → [ssi.inc](https://ssi.inc)

> 머리카락이 0에 수렴할수록 지능은 발산한다. 그 산 증인.

### Andrej Karpathy — [`@karpathy`](https://github.com/karpathy)

스킬 레포는 아니지만, LLM을 모낭 한 올까지 바닥부터 이해하게 해주는 교과서들. 광채 그 자체라 영감/학습용으로 팔로업.

- [`nanochat`](https://github.com/karpathy/nanochat) — 100달러로 만드는 풀스택 ChatGPT
- [`nanoGPT`](https://github.com/karpathy/nanoGPT) — 가장 단순한 GPT 학습 레포
- [`llm.c`](https://github.com/karpathy/llm.c) — 순수 C/CUDA LLM 학습
- [`micrograd`](https://github.com/karpathy/micrograd) — 한 줌짜리 autograd 엔진
- [`LLM101n`](https://github.com/karpathy/LLM101n) — LLM 풀스택 강의 (진행 중)

> 새 아저씨를 모시는 법은 [FOLLOW.md](FOLLOW.md) 참고.

---

## 🛠️ 쓰는 법

### 0. 클론할 때 — 두피까지 통째로 가져오기 (submodule 포함)
```bash
git clone --recurse-submodules <this-repo-url>
# 머리만 받고 두피를 빼먹었다면
git submodule update --init --recursive
```

### (a) 윤기 받기 — 아저씨가 정수리를 한 번 더 닦으면 우리도 같이 맨들맨들
원본이 갱신될 때마다 내 vendor도 한 톤 더 광이 난다. 빛은 위에서 흘러내린다.
```bash
git submodule update --remote vendor/mattpocock-skills
git add vendor/mattpocock-skills && git commit -m "chore: bump mattpocock/skills"
```

### (b) 원본 그대로 쓰기 — Claude Code 두피에 직접 이식 (심볼릭 링크)
원본 한 올도 건드리지 않고, 그 광택을 내 `.claude`로 그대로 끌어온다.
```bash
ln -s "$(pwd)/vendor/mattpocock-skills/skills/engineering/tdd" ~/.claude/skills/tdd
```

### (c) 내 머리에 맞게 빛내기 — 복사 후 개조
복사본을 내 두상에 맞춰 다듬는다. `vendor/` 원본은 신성불가침, 면도날 한 번 안 댄다.
```bash
cp -r vendor/mattpocock-skills/skills/engineering/tdd skills/my-tdd
# 이제 skills/my-tdd 를 입맛대로 민다.
```

자세한 개조 워크플로는 [skills/README.md](skills/README.md) 참고.

---

## 📁 구조

```
대머지터리/
├── README.md                  # 지금 보고 있는 이 파일
├── FOLLOW.md                  # 새 대머리 아저씨 모시는 법
├── vendor/                    # 원본 두피 (submodule, 면도날 반입 금지)
│   └── mattpocock-skills/     # github.com/mattpocock/skills
└── skills/                    # 내가 복사·개조해 직접 빛낸 스킬
```

원칙: **`vendor/`는 성역이다. 빗질도 면도도 `skills/`에서만 한다.**

---

<p align="center"><em>머리카락은 떠나도 코드는 남는다.<br>나는 대머리 아저씨들을 믿는다.</em> 🧑‍🦲</p>
