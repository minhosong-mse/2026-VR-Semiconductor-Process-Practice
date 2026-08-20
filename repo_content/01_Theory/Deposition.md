# Deposition

## PVD

PVD에서는 Source/Target에서 나온 입자가 기판으로 이동해 박막을 형성합니다. Sputtering에서는 Plasma의 Ion Bombardment가 Target atom을 방출시키고, 방출된 물질이 기판에 도달해 증착됩니다.

### Key Point

- Line-of-Sight 영향이 큼
- Pressure와 Mean Free Path가 입자 이동 방향성에 영향
- Step Coverage와 Uniformity가 구조와 조건에 따라 제한될 수 있음

## CVD

CVD는 Gas Precursor가 기판까지 이동한 뒤 **표면 화학반응**을 통해 박막을 형성합니다.

### Key Point

- Gas Transport와 Surface Reaction을 함께 고려
- PVD와 같은 Mean Free Path 개념을 그대로 적용해 Step Coverage를 설명하면 안 됨
- PECVD는 Plasma를 활용해 반응을 촉진하는 방식으로 이해

## ALD

ALD는 표면 반응이 포화되는 **Self-limiting reaction**을 이용해 cycle 단위로 막 두께를 제어합니다.

```text
Precursor A
  ↓
Surface Saturation
  ↓
Purge
  ↓
Precursor B
  ↓
Surface Reaction
  ↓
Purge
```

### Trade-off

- 장점: Conformality · Thickness Control · High Aspect Ratio 대응
- 고려점: 낮은 Throughput · 불필요한 영역에도 Conformal deposition 가능

ALD의 장점은 후속 Etch, CMP, Patterning과 같은 Integration 문제까지 연결해서 판단해야 합니다.
