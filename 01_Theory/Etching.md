# Etching

Etching은 필요한 물질을 원하는 위치와 형상으로 제거하는 공정입니다.

## Two Classification Axes

### Profile

- Isotropic: 여러 방향으로 식각 진행
- Anisotropic: 특정 방향의 식각이 우세

### Method

- Wet Etch: 액상 Etchant와의 화학반응
- Dry Etch: Gas/Plasma의 Radical과 Ion을 활용

> `Wet = Isotropic`, `Dry = Anisotropic`을 같은 정의로 외우기보다 **분류 기준 자체가 다르다**는 점을 먼저 구분했습니다.

## Main Evaluation Parameters

### Uniformity
Wafer 내 위치에 따른 Etch Rate 또는 Etch Depth의 편차를 확인합니다.

### Etch Rate & Selectivity
빠른 제거와 함께 Target 물질을 다른 layer보다 선택적으로 제거할 수 있어야 합니다.

### Etching Profile
Vertical profile, CD 변화, Etch Bias, Undercut 등을 확인합니다.

### Damage & Surface Morphology
Plasma damage, roughness, surface quality를 함께 평가합니다.

## Wet Etch

```text
Etch → Rinse → Dry
```

높은 Selectivity와 Batch 처리 측면의 장점이 있지만, 미세 구조의 방향성 제어에는 한계가 있을 수 있습니다.

## Dry Etch

Plasma에서 생성되는 Radical과 Ion은 역할이 다릅니다.

- Radical: 주로 Chemical Reaction
- Ion: Physical Bombardment와 Directionality에 기여

Dry Etch에서는 반응 생성물이 표면에서 떨어져 나와 배출될 수 있어야 지속적인 식각이 가능합니다.

## RIE Thinking

RIE에서 Ion이 Sidewall에 전혀 도달하지 않는 것은 아닙니다. 중요한 것은 `0인가/1인가`가 아니라 **어떤 Mechanism이 상대적으로 지배적인가**를 판단하는 것입니다.
