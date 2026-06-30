# 새 대머리 아저씨 모시는 법

존경하는 새 아저씨(혹은 그냥 잘 만든 레포)를 팔로업 대상에 추가하는 절차.

## 스킬/코드 레포를 submodule로 추가할 때

```bash
git submodule add <repo-url> vendor/<short-name>
git commit -m "follow: add <name>"
```

그 다음 [README.md](README.md)의 **대머리 명예의 전당**에 한 줄 추가한다.

```markdown
### <이름> — [`owner/repo`](https://github.com/owner/repo)
한 줄 소개. → `vendor/<short-name>/`
```

## 스킬 레포가 아니라 그냥 "읽을거리/영감"일 때

submodule로 박지 말고, README 명예의 전당에 **링크만** 추가한다.
(Karpathy 섹션이 이 케이스의 예시다.)

## 후보 명단 (언젠가 모실 분들)

- Simon Willison — `llm` CLI, datasette, 블로그
- George Hotz (geohot) — tinygrad
- Mitchell Hashimoto — ghostty, 각종 인프라 도구

> 기준: **"내가 프롬프트 잘 짜는 것보다 이 사람 결과물 가져다 쓰는 게 빠르다"** 싶으면 합격.
