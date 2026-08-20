# VR을 활용한 반도체 공정 실습

> Semiconductor Process Theory · Virtual Process Practice · PT & Q&A  
> 숭실대학교 차세대반도체 혁신융합대학사업단 · 2026.08.13–2026.08.14

반도체 주요 공정을 이론으로 정리한 뒤, 가상 공정 환경에서 **PVD, PECVD, Etch, Photolithography**의 공정 흐름과 Parameter 변화에 따른 결과 경향을 확인한 단기강좌 기록입니다.

강좌 후반에는 제한시간 내 **Wet Etch vs Dry Etch** 비교 발표를 준비하고 Q&A를 수행하며, 단순한 공정 정의보다 다음 사고 흐름을 중심으로 정리했습니다.

```text
Process Parameter
      ↓
Physical / Chemical Mechanism
      ↓
Process Result
      ↓
Trade-off
      ↓
Process Window / Engineering Decision
```

> **Public documentation note**  
> 본 저장소는 교육기관의 원본 강의자료, 슬라이드 이미지, XR/VR 교육 화면, 공개 여부가 불분명한 Recipe 수치를 재배포하지 않습니다. 공개 가능한 범위에서 직접 재구성한 학습 내용과 활동 기록만 정리합니다.

---

## Course Overview

| Item | Details |
| :--- | :--- |
| **Course** | VR을 활용한 반도체 공정 실습 |
| **Period** | 2026.08.13–2026.08.14 |
| **Duration** | 12 hours |
| **Organizer** | 숭실대학교 차세대반도체 혁신융합대학사업단 |
| **Main Topics** | Deposition · Etching · Photolithography · Plasma · Process Parameter |
| **Virtual Practice** | Reactive Sputtering · PECVD · Ti Etch · Photolithography Track |
| **Team PT** | Wet Etch vs Dry Etch · 제한시간 발표 준비 및 Q&A |
| **Status** | ✅ Completed |

---

## Certificate of Completion

| Item | Details |
| :--- | :--- |
| Course | VR을 활용한 반도체 공정 실습 |
| Period | 2026.08.13–2026.08.14 |
| Duration | 12 hours |
| Organizer | 숭실대학교 차세대반도체 혁신융합대학사업단 |
| Status | Completed |

<p align="center">
  <a href="./certificate/2026_VR_Semiconductor_Process_Practice_Certificate.pdf">
    <img src="./certificate/2026_VR_Semiconductor_Process_Practice_Certificate.png"
         width="58%"
         alt="VR을 활용한 반도체 공정 실습 이수증">
  </a>
</p>

<p align="center">
  <a href="./certificate/2026_VR_Semiconductor_Process_Practice_Certificate.pdf">
    📄 View Certificate PDF
  </a>
</p>

---

## Training Flow

| Stage | What I Worked On | Main Focus |
| :---: | :--- | :--- |
| **1. Theory** | Deposition, Etching, Photolithography, Plasma | 공정별 Mechanism과 핵심 Parameter 이해 |
| **2. Virtual Practice** | PVD, PECVD, Ti Etch, Photo Track | Parameter 변화에 따른 결과 Trend 관찰 |
| **3. Team PT** | Wet Etch vs Dry Etch | 비교 → Trade-off → 공정 선택 논리 구성 |
| **4. Q&A** | 공정 우선순위·메커니즘·Integration 질문 | Why와 Follow-up 질문에 대응하는 훈련 |
| **5. Reflection** | 강사 피드백 및 발표 복기 | Process Window 중심 사고와 PT 구조 개선 |

---

## Virtual Practice Summary

| Practice | Main Parameter / Point | Observed or Learned Trend |
| :--- | :--- | :--- |
| **Reactive Sputtering** | Reactive Gas Flow | O₂ 조건 변화가 Target 상태와 증착 거동에 영향을 줄 수 있음을 확인 |
| **PECVD TEOS-SiO₂** | TEOS Gas Flow | 실습 조건에서 Precursor 증가와 Uniformity 사이의 Trade-off 관찰 |
| **Ti Etch** | Chamber Pressure · RF Power | Etch Rate만이 아니라 Damage·Profile·Plasma 안정성을 함께 고려 |
| **Photolithography Track** | HMDS · Coating · Bake · Alignment · Develop | Pattern 형성뿐 아니라 Layer Alignment와 Process Margin의 중요성 확인 |

> 실습에서 사용한 상세 Recipe 수치와 교육용 장비 화면은 공개하지 않습니다. 장비별 원인이 명확하지 않은 결과는 **“실습에서 관찰한 경향”**과 **“일반적인 이론 해석”**을 구분해 기록합니다.

---

## Team PT — Wet Etch vs Dry Etch

강좌 후반에는 제한된 준비시간 안에 Wet Etch와 Dry Etch를 비교하는 팀 발표를 구성했습니다.

### Presentation Flow

```text
Definition / Classification
        ↓
What makes a good etch?
        ↓
Wet Etch Mechanism
        ↓
Dry Etch Mechanism
        ↓
Trade-off Comparison
        ↓
Material / Application Selection
        ↓
Conclusion
```

### My Part

발표에서 다음 내용을 중심으로 정리했습니다.

- Etch 결과를 평가하는 주요 Parameter
  - Uniformity
  - Etch Rate & Selectivity
  - Etching Profile
  - Damage & Surface Morphology
- Wet Etch의 화학반응 기반 제거 과정
- Dry Etch의 Radical / Ion 기반 표면 반응과 방향성

### Final Message

> 미세 Pattern과 High Aspect Ratio 구조에서는 Dry Etch의 Profile Control이 중요하지만, 높은 Selectivity와 낮은 Damage가 필요한 공정에서는 Wet Etch가 여전히 필요합니다.  
> 따라서 공정 선택의 기준은 **“어느 방식이 더 우수한가”가 아니라 “현재 공정 목적에 어느 방식이 더 적합한가”**입니다.

▶ [View PT Summary](./03_PT_Presentation/Wet_vs_Dry_Etch.md)  
▶ [View Presentation Feedback](./03_PT_Presentation/Presentation_Feedback.md)

> 원본 발표자료는 제3자 이미지와 교육자료가 포함되어 있어 공개 저장소에 업로드하지 않습니다.

---

## Interview-style Q&A

이번 활동에서 가장 크게 얻은 부분은 공정 개념을 단순히 정의하는 것이 아니라, **선택의 근거와 Trade-off를 설명하는 방식**을 반복적으로 훈련한 점입니다.

대표 질문 주제:

- Uniformity와 목표 Etch Depth 중 어떤 항목을 먼저 확보할 것인가?
- Wet Etch에서 Buffer가 필요한 이유는 무엇인가?
- ALD의 Self-limiting은 실제로 어떤 메커니즘인가?
- ALD의 Conformality가 Integration 단계에서 어떤 문제를 만들 수 있는가?
- 같은 Mean Free Path 개념이 PVD와 LPCVD에서 다르게 보이는 이유는 무엇인가?
- RIE에서 Sidewall 충돌 가능성이 있는데도 Anisotropy가 유지되는 이유는 무엇인가?
- PEB 온도를 단순히 높이는 것이 왜 좋은 해결책이 아닌가?
- High-NA에서도 Resolution–DOF Trade-off가 남는다면 어떻게 Process Window를 확보하는가?

▶ [View Actual Q&A Review](./04_Interview_QA/Actual_Questions.md)  
▶ [View Answer Framework](./04_Interview_QA/Answer_Framework.md)

---

## Repository Structure

```text
.
├─ README.md
├─ PUBLICATION_POLICY.md
├─ certificate/
│  ├─ 2026_VR_Semiconductor_Process_Practice_Certificate.pdf
│  └─ 2026_VR_Semiconductor_Process_Practice_Certificate.png
├─ 01_Theory/
│  ├─ README.md
│  ├─ Deposition.md
│  ├─ Etching.md
│  ├─ Photolithography.md
│  └─ Plasma_and_Process_Window.md
├─ 02_XR_Practice/
│  ├─ README.md
│  ├─ 01_Reactive_Sputtering.md
│  ├─ 02_PECVD_TEOS_SiO2.md
│  ├─ 03_Ti_Etch.md
│  └─ 04_Photolithography_Track.md
├─ 03_PT_Presentation/
│  ├─ Wet_vs_Dry_Etch.md
│  └─ Presentation_Feedback.md
├─ 04_Interview_QA/
│  ├─ Actual_Questions.md
│  └─ Answer_Framework.md
└─ 05_Reflection/
   └─ What_I_Learned.md
```

---

## Key Takeaways

- 공정 변수는 단독으로 평가하기보다 **Rate, Uniformity, Profile, Damage, Selectivity**의 Trade-off로 보아야 합니다.
- 같은 물리량도 PVD, CVD, Etch처럼 **공정 메커니즘이 다르면 결과에 미치는 영향이 달라질 수 있습니다.**
- 장비 실습에서는 Recipe 값을 외우는 것보다 **Parameter 변화가 결과를 바꾸는 방향과 이유**를 설명하는 것이 중요했습니다.
- PT에서는 정보를 많이 나열하는 것보다 **비교 후 판단을 내리고 결론까지 연결하는 구조**가 중요했습니다.
- 면접형 Q&A에서는 `결론 → 이유 → Mechanism → Trade-off → 최적화 방향` 순서가 답변을 안정적으로 만드는 데 도움이 됐습니다.

---

## Public Documentation Policy

본 저장소의 공개 범위와 제외 자료는 [`PUBLICATION_POLICY.md`](./PUBLICATION_POLICY.md)에 정리했습니다.
