---
id: 550e8400-e29b-41d4-a716-446655440000
category: "[[10_Wiki/Skills]]"
confidence_score: 0.95
tags: [P-Reinforce, RL, KnowledgeAgent, Karpathy]
last_reinforced: 2026-08-18
github_commit: "init"
---

# [[P-Reinforce_Skill]]

## 📌 한 줄 통찰 (The Karpathy Summary)
> 파편화된 정보를 던지면, 강화학습 기반 자율 에이전트가 영속적 위키로 변환한다.

## 📖 구조화된 지식 (Synthesized Content)
- **추출된 패턴:** RL 보상 함수(R = w1·분류정확도 + w2·그래프연결성 + w3·사용자만족도)로 지식 배치를 최적화한다
- **세부 내용:**
  - 00_Raw/ 폴더 실시간 감시 → 자동 파이프라인 실행
  - 유사도 85% 이상이면 기존 폴더, 미만이면 새 폴더 생성
  - 폴더 내 파일 12개 초과 시 세분화 제안
  - 모든 변화를 GitHub에 타임라인으로 보존

## ⚠️ 모순 및 업데이트 (Contradictions & RL Update)
- **과거 데이터와의 충돌:** 없음 (최초 문서)
- **정책 변화:** 초기 가중치 w1=0.4, w2=0.35, w3=0.25로 시작

## 🔗 지식 연결 (Graph)
- **Parent:** [[10_Wiki/Skills]]
- **Related:** [[10_Wiki/Topics]], [[20_Meta/Policy]]
- **Raw Source:** [[00_Raw/2026-08-18/P-Reinforce_Skill.md]]
