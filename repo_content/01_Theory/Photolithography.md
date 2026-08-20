# Photolithography

Photolithography는 빛, Mask, Photoresist를 이용해 wafer 표면에 원하는 Pattern을 형성하는 공정입니다.

## Process Flow

```text
Surface Preparation
      ↓
PR Coating
      ↓
Soft Bake
      ↓
Alignment & Exposure
      ↓
Post-Exposure Bake
      ↓
Development
      ↓
Hard Bake / Inspection
```

## Alignment

반도체 소자는 여러 Layer를 순차적으로 형성하기 때문에, 새 Pattern이 기존 구조와 정확한 위치에 맞아야 합니다.

Alignment/Overlay 오차는 Layer 연결과 전기적 특성, 수율에 영향을 줄 수 있습니다.

## Resolution and DOF

Photolithography에서는 더 작은 Pattern을 구현하는 Resolution과 공정 허용범위인 Depth of Focus 사이의 Trade-off를 함께 봐야 합니다.

High-NA와 같은 기술 발전도 물리적 Trade-off를 완전히 없애기보다, Resist·Focus Control·평탄화·Mask/Etch/Metrology 최적화를 함께 사용해 Process Window를 확보하는 방향으로 이해했습니다.

## PEB

PEB는 단순히 PR을 더 강하게 굳히는 단계가 아니라, 노광 후 생성된 반응종의 확산과 반응을 제어해 Pattern 형성을 안정화하는 과정입니다.

따라서 `온도를 더 높이면 더 좋다`는 방식으로 접근하기보다 **해당 단계의 목적에 맞는 조건 선택**이 중요합니다.
