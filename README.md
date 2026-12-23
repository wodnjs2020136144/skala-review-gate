# 교안 정리 게이트

AI가 정리한 학습 가이드를 다른 회사의 AI가 검토하고, 통과할지는 코드가 정합니다.

개인 작업 · 2026.08 – · [포트폴리오에서 보기](https://hwangjaewon.vercel.app/work/review-gate/)

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="docs/architecture-dark.png">
  <img src="docs/architecture.png" alt="Claude가 정리한 자료를 다른 회사 모델이 리뷰하고, gate.py가 통과, 막힘, 사람 판단으로 나누는 구조">
</picture>

## 무엇을 검사하나

| 검사하는 것 | 검사하지 않는 것 |
|---|---|
| 리뷰가 있는지, 지적의 형식이 맞는지 | 내용이 사실인지 |
| 다른 작업의 리뷰를 가져오지 않았는지 | 지적이 옳은지 |
| 교안의 모든 쪽을 넣거나 뺀 이유가 있는지 | |

첫 게이트는 75쪽 중 2쪽만 정리해도 통과했습니다. 리뷰에서 찾은 빈틈을 하나씩 시험으로 옮겼습니다.

## 실행

Python 3만 있으면 됩니다.

```bash
python3 test_gate.py     # 시험 68개

# 75쪽짜리 교안의 처분표 검사
python3 gate.py --coverage coverage.tsv docs/ --total-pages 75
```

종료 코드는 0이 통과, 1이 막힘, 2가 사람이 정할 일입니다. 파일 형식은 `gate.py` 맨 위에 적혀 있습니다.

## 문서

- [`AGENT_WORKFLOW.md`](AGENT_WORKFLOW.md): 어떤 작업을 리뷰할지 정하는 기준과 절차
- [`metrics.tsv`](metrics.tsv): 작업마다 남긴 리뷰 기록

강의 교안과 작업별 리뷰 파일은 강의 내용이 들어 있어 넣지 않았습니다.
