# Chapter 3 — Ti Etch

## Objective

Ti Etch 가상 장비 실습에서 Chamber Pressure와 RF Power가 Etch behavior에 미치는 영향을 확인했습니다.

## Main Parameters

- Chamber Pressure
- RF Power
- Plasma condition

## Pressure

실습에서는 Pressure가 증가할 때 Etch Rate가 단순 선형으로 증가하지 않고, 특정 영역 이후 변화 양상이 달라질 수 있는 Trend를 확인했습니다.

> 상세 Curve와 Recipe 수치는 교육용 조건이므로 공개하지 않습니다.

## RF Power

Power 증가는 Plasma 상태와 반응 species 생성에 영향을 줄 수 있지만, 동시에 Ion Bombardment와 Damage risk도 증가시킬 수 있습니다.

## Engineering Point

```text
Higher Etch Rate
      ↕ Trade-off
Damage / Profile / Plasma Stability
```

## What I Learned

> Etch Recipe에서는 최대 Rate를 찾는 것보다 **Rate, Damage, Profile, Plasma stability를 함께 만족하는 Process Window**가 중요합니다.
