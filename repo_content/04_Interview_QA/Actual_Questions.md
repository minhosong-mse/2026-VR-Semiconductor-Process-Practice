# Actual Q&A Review

> 아래 내용은 강좌 중 실제 질문 흐름을 복기해 **본인의 언어로 재구성한 학습 기록**입니다. 원본 교육자료나 질문지를 복제한 것이 아닙니다.

## 1. Uniformity vs. Target Etch Depth

### Question
둘 중 하나를 먼저 확보해야 한다면 Uniformity와 목표 Depth 중 무엇을 우선할 것인가?

### What is being tested?
- 우선순위를 정할 수 있는가?
- 선택의 공정적 근거를 설명할 수 있는가?
- 반대 Parameter의 중요성을 인정하면서 답을 보완할 수 있는가?

### Better Answer Structure
목표 공정 기능을 먼저 만족시키는 항목을 우선한 뒤, 최종적으로 wafer-level variation도 specification에 들어오도록 최적화한다고 답합니다.

---

## 2. Why is a Buffer needed in Wet Etch?

### What is being tested?
`Buffer = pH 조절`이라는 암기에서 끝나지 않고, 화학 조건의 변화가 Etch Rate와 Selectivity, 재현성에 영향을 줄 수 있다는 점까지 설명하는지 확인합니다.

---

## 3. What does Self-limiting mean in ALD?

### What is being tested?
정의를 외우는 대신 Surface site saturation과 cycle 기반 반응을 자기 언어로 설명할 수 있는지 확인합니다.

---

## 4. What happens to unwanted top-surface film in ALD gap fill?

### What is being tested?
Conformal deposition의 장점이 동시에 불필요한 영역의 deposition이라는 Integration 문제를 만들 수 있음을 인식하는지 확인합니다.

### Integration Direction
Etch-back, CMP, Patterning, Selective process 등 후속 공정과 연결해 설명합니다.

---

## 5. Why can Mean Free Path lead to different Step Coverage behavior in PVD and CVD?

### What is being tested?
하나의 물리량을 모든 공정에 동일하게 적용하지 않고, 먼저 **공정 Mechanism 차이**를 구분하는지 확인합니다.

- PVD: Source-to-substrate transport / Line-of-sight influence
- CVD: Gas transport + Surface reaction

---

## 6. Why does RIE remain anisotropic even if ions can reach sidewalls?

### What is being tested?
예외가 `0인지 아닌지`보다 어떤 Mechanism이 지배적인지 설명하는 능력을 확인합니다.

Ion directionality와 bottom bombardment가 상대적으로 우세하기 때문에 전체 Profile이 anisotropic하게 형성될 수 있다는 방향으로 답합니다.

---

## 7. Why not simply raise PEB temperature?

### What is being tested?
두 공정 단계가 모두 `Bake`라는 이름을 갖더라도 목적이 다르다는 점을 구분하는지 확인합니다.

PEB는 반응과 확산을 제어하는 단계이므로 과도한 조건은 CD와 Pattern quality에 불리할 수 있습니다.

---

## 8. High-NA improves resolution, but what about DOF?

### What is being tested?
기술 발전이 근본 Trade-off를 완전히 없애는 것이 아니라, 주변 공정까지 함께 최적화해 Process Window를 확보한다는 관점을 갖고 있는지 확인합니다.

---

## Common Pattern Found

```text
Choose one
   ↓
Explain why
   ↓
Follow-up attacks the weak side
   ↓
Do not withdraw immediately
   ↓
Clarify the condition / priority
   ↓
Return to final multi-spec optimization
```
