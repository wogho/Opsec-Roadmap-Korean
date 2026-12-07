# Operational Security 운영 보안 한국어 가이드

문서 식별자: OPSEC-KR-WP-002 · 유형: 기술 백서 · 버전: 3.5 · 상태: 기준선 · 기준일: 2026-12-07

<p align="center">
  <img src="assets/images/Qubesosoverviewv2.jpg" alt="Qubes OS 구획과 Whonix Gateway·Workstation 격리 구조 개요" width="705">
  <br>
  <sub>Qubes OS 구획 및 Whonix Gateway·Workstation 격리 구조</sub>
</p>

## 이 가이드는

내 정보를 볼 수 있는 상대를 가족·지인부터 플랫폼, 범죄자, 통신사, 수사기관까지 여섯 유형으로 나누고 신원·기기·네트워크·데이터·통신 영역별로 기술 구조, 공격 기법, 방어 설계를 분석한다. 단계는 L1 기본(모든 사람), L2 분리(가족·지인·스토커), L3 익명(실명과 분리된 활동)의 세 가지다. 내 상황에 맞는 [적용 프로파일](08_적용-프로파일/00_영역-개요.md)부터 시작한다.

## 제3자 여섯 유형

| ID | 제3자 | 핵심 대응 |
|---|---|---|
| T1 | 가족·동거인·배우자·연인 | 본인 단독 명의·계정, 생체인증 정리, 위치·가족 공유 해제, 스토커웨어·차량 추적 점검 |
| T2 | 지인·친구·동료·고용주·커뮤니티 | 자랑 금지, 인터넷 활동 발설 금지, 연락처 기반 노출 차단, 업무·개인 분리 |
| T3 | 플랫폼·광고 사업자·데이터 브로커 | 구획별 계정·브라우저·별칭 이메일, 광고 ID 삭제, 가입 최소화·탈퇴 |
| T4 | 범죄자·스토커·표적 공격자 | 패스키·보안 키, 유심보호, 명의도용 차단, 메타데이터 제거, 주소 비공개 |
| T5 | 통신사·ISP·서비스 운영자·내부자 | 종단간 암호화, VPN·Tor, 사업자가 열 수 없는 백업 |
| T6 | 정부·수사기관 | 사업자가 넘길 데이터 최소화, 복구키 오프라인, 전원 끈 상태(BFU), 진술거부권·변호인·참여권 |

자세히: [기준 위협 모델](00_백서-안내/03_기준-위협-모델.md)

## Knowledge Graph (관계성 지도)

**탐색:** [OPSEC 지식그래프 허브](09_부록/08_OPSEC-지식그래프-허브.md) · [기준 위협 모델](00_백서-안내/03_기준-위협-모델.md) · [참고문헌](09_부록/05_참고문헌.md) · [품질 검증 기록](09_부록/07_품질-검증.md)

이 Vault는 문서를 단순한 장 목록이 아니라 위협 모델 → 위험 평가 → 통제 영역 → 운영·대응 → 검증 증거 → 위협 모델 갱신의 폐루프로 연결한다. 실선은 통제 결정이나 운영 결과가 다음 노드의 입력이 되는 관계를, 점선은 적용 환경에 따라 통제를 조정하는 관계를 뜻한다.

> [!TIP]
> **Obsidian에서 관계 지도 열기:** [OPSEC 관계성 지도](00_백서-안내/OPSEC%20관계성%20지도.canvas)를 열면 핵심 문서와 관계를 이동·확대할 수 있는 Canvas로 탐색할 수 있다. 전체 링크망은 Obsidian의 Graph View에서 확인한다.

```mermaid
graph TD
    %% ── 진입점과 위협 모델 ──
    START((운영 환경)) --> TM["[G1] 기준 위협 모델"]
    TM --> ASSET["자산·보호 목표"]
    TM --> ACTOR["위협 행위자 T1–T6"]
    TM --> PATH["공격 경로·신뢰 경계"]
    ASSET --> RA["[G2] 위험 평가·통제 선정"]
    ACTOR --> RA
    PATH --> RA

    %% ── 핵심 통제 영역 ──
    RA --> IAM["[C1] 신원·접근"]
    RA --> DEV["[C2] 기기·플랫폼"]
    RA --> NET["[C3] 네트워크·메타데이터"]
    RA --> DATA["[C4] 데이터·암호화"]
    RA --> COM["[C5] 통신·협업"]

    %% ── 통제 간 의존 관계 ──
    IAM --> DATA
    DEV --> DATA
    DEV --> COM
    NET --> COM
    DATA --> COM

    %% ── 운영화와 대응 ──
    IAM --> OPS["[O1] 운영·대응"]
    DEV --> OPS
    NET --> OPS
    DATA --> OPS
    COM --> OPS
    OPS --> CHANGE["변경관리·기준선"]
    OPS --> MON["모니터링·탐지"]
    OPS --> IR["사고 대응·복구"]

    %% ── 검증과 위협 모델 환류 ──
    CHANGE --> EVI["[A1] 검증 증거"]
    MON --> EVI
    IR --> EVI
    EVI --> RES["잔여 위험·수용 결정"]
    RES -->|가정·우선순위 갱신| TM

    %% ── 횡단 인터페이스 ──
    PROF["적용 프로파일"] -. 환경별 조정 .-> RA
    HUMAN["인간 요인·실패 관리"] -. 오구성·절차 실패 .-> OPS
    CAT["통제 카탈로그"] -. 통제 ID·검증 기준 .-> RA
    REF["표준·공식 근거"] -. 근거·한계 .-> EVI

    %% ── 레이어별 스타일 ──
    classDef entry fill:#862e9c,color:#fff,stroke:#5f1f70,stroke-width:2px;
    classDef governance fill:#c92a2a,color:#fff,stroke:#8f1d1d,stroke-width:2px;
    classDef identity fill:#f59f00,color:#212529,stroke:#a66b00,stroke-width:2px;
    classDef platform fill:#1971c2,color:#fff,stroke:#0b4f8a,stroke-width:2px;
    classDef network fill:#1098ad,color:#fff,stroke:#087484,stroke-width:2px;
    classDef data fill:#2f9e44,color:#fff,stroke:#237333,stroke-width:2px;
    classDef communication fill:#7048e8,color:#fff,stroke:#4c2fb0,stroke-width:2px;
    classDef operations fill:#e8590c,color:#fff,stroke:#9d3b08,stroke-width:2px;
    classDef assurance fill:#087f5b,color:#fff,stroke:#05563e,stroke-width:2px;
    classDef interface fill:#f1f3f5,color:#212529,stroke:#868e96,stroke-width:1.5px,stroke-dasharray:5 3;

    class START entry;
    class TM,ASSET,ACTOR,PATH,RA governance;
    class IAM identity;
    class DEV platform;
    class NET network;
    class DATA data;
    class COM communication;
    class OPS,CHANGE,MON,IR operations;
    class EVI,RES assurance;
    class PROF,HUMAN,CAT,REF interface;
```

### 레이어별 읽기

- 🔴 **거버넌스:** 운영 환경 → 위협 모델 → 위험 평가. 자산·상대·공격 경로가 통제 우선순위를 결정하는지 확인한다.
- 🟡 🔵 🟢 🟣 **핵심 통제:** 위험 평가 → 신원·단말·네트워크·데이터·통신. 통제가 보호 대상과 신뢰 경계에 직접 대응하는지 확인한다.
- 🟠 **운영화:** 통제 → 변경관리·탐지·사고 대응. 통제가 반복 가능한 운영 및 복구 절차로 구현되는지 확인한다.
- 🟢 **보증·환류:** 검증 증거 → 잔여 위험 → 위협 모델 갱신. 시험 결과와 한계가 다음 위험 평가에 반영되는지 확인한다.
- ⚪ **횡단 인터페이스:** 프로파일·인간 요인·카탈로그·근거가 핵심 경로를 보완한다. 환경과 증거가 기준선을 조정하되 판단을 대체하지 않는지 확인한다.

### 문서 접근 경로

- [가이드 안내](00_백서-안내/00_백서-홈.md): 나와 제3자의 정의, 범위, 행동 등급, 기준 위협 모델(T1~T6)
- [OPSEC 기초](01_OPSEC-기초/00_영역-개요.md): 수명주기, 위협 모델링(r/opsec 원칙), 위험 평가, 인간 요인, 핵심 행동수칙 20, 오픈소스와 검증 가능성
- [신원과 접근](02_신원과-접근/00_영역-개요.md): 구획·페르소나, 비밀번호·패스키·보안 키 비교(YubiKey·Nitrokey)·복구, 전화번호·본인인증·명의도용 차단, 이메일 별칭, 결제·주소·택배, 송금·현금·암호화폐(Monero, Zcash, Aleph Zero) 추적
- [기기와 플랫폼](03_기기와-플랫폼/00_영역-개요.md): OS 선택(Windows 설정·Qubes·Whonix·Tails), 패치, 휴대폰 잠금·BFU, 가정 내 기기·스토커웨어·차량 추적, 노트북 구매 경로·중고 기기·SBC, 악성코드 폴더 검사·샌드박스·VirusTotal 노출
- [네트워크와 메타데이터](04_네트워크와-메타데이터/00_영역-개요.md): 식별자와 익명성 집합, VPN 사업자 선택(익명 구매·정부 협조 이력)·Tor·킬스위치, DNS·브라우저·무선, 브라우저·검색엔진 선정, 위치정보(Google 위치 기록 논란·지오펜스 영장), 서버리스 인프라와 계정 연결, 공용 와이파이(체인 매장·캡티브 포털·VPN 연결 전 구간)
- [데이터와 암호화](05_데이터와-암호화/00_영역-개요.md): 최소화, 암호화와 복구키, 백업·확실한 삭제(NIST SP 800-88, 물리 파기), 파일 검증·메타데이터 제거·공유
- [통신과 협업](06_통신과-협업/00_영역-개요.md): 메신저, 게시 위험·문체 분리, 디지털 발자국 정리, 사회적 요인과 침묵의 규율
- [운영과 대응](07_운영과-대응/00_영역-개요.md): 점검 루틴·노출 경보, 사고 시나리오 10개, 훈련·지표, 법적 절차 대응
- [적용 프로파일](08_적용-프로파일/00_영역-개요.md): P1 일반 개인, P2 가족·지인 분리, P3 고위험 익명활동, P4 여행과 국경
- [부록](09_부록/00_영역-개요.md): 용어집, 통제 카탈로그, 워크시트, 점검표, 참고문헌, 도구 평가, 원본 대조표, 추가 강화 항목

## 빠른 시작 (30분)

1. [위협 모델 워크시트](09_부록/03_위협-모델-워크시트.md)에서 "누구로부터 무엇을" 지킬지 적는다.
2. [핵심 행동수칙 20](01_OPSEC-기초/05_핵심-행동수칙.md)을 읽는다. 특히 2번: 자랑하지 않고 내 인터넷 활동을 누구에게도 말하지 않는다.
3. 비밀번호 관리자를 설치하고 이메일·통신사·은행부터 고유 비밀번호와 패스키로 바꾼다.
4. 통신사 유심보호서비스를 켜고 엠세이퍼 가입제한과 여신거래·비대면 계좌개설 안심차단을 신청한다.
5. 휴대폰 잠금을 6자리 이상 PIN으로 바꾸고 다른 사람의 지문·얼굴을 지우고 위치 공유 목록을 비운다.
6. 내 상황에 맞는 [프로파일](08_적용-프로파일/00_영역-개요.md)을 골라 순서대로 적용하고 [점검표](09_부록/04_점검표.md)로 확인한다.

## 범위와 사용 원칙

- 이 가이드는 합법적인 사생활 보호용이다. 타인 감시, 범죄 은닉, 증거인멸, 수사방해 방법은 다루지 않는다.
- 생명·신체 위협은 112, 스토킹·가정폭력 상담은 1366, 성적 이미지 유포는 02-735-8994, 법률 상담은 132가 먼저다 → [사고대응](07_운영과-대응/02_사고대응과-복구.md)
- 수사기관과 마주치면 [법적 절차 대응](07_운영과-대응/04_법적-절차-대응.md)에 따라 권리를 행사하고 변호인과 상의한다.
- 도구·제도는 바뀐다. 3개월마다 [평가 대장](09_부록/06_기술-제품-평가-대장.md)과 [품질 검증](09_부록/07_품질-검증.md)의 기준일을 확인한다.

## 문체 검수

모든 문서는 AI가 쓴 글의 흔적을 지우고 자연스러운 한국어로 읽히도록 세 단계 검사를 거쳐 다듬었다.

| 단계 | 도구 | 검사 내용 |
|---|---|---|
| 1 | [Wikipedia: Signs of AI writing](https://en.wikipedia.org/wiki/Wikipedia:Signs_of_AI_writing) | 위키백과 편집자들이 정리한 AI 글쓰기 특징. 줄표(—) 남용, 굵은 글씨 남발, 곡선따옴표, 이모지, "결론적으로"식 요약 문구, 과장된 의의 부여, 출처 없는 권위 호출, 챗봇 말투, 자리표시자 |
| 2 | [NomaDamas/k-skill](https://github.com/NomaDamas/k-skill)의 `korean-humanizer` | 한국어 AI 흔적 분류표(심각도 S1~S3). 번역투("~에 대해", "~를 통해", "~에 있어서"), 이중 피동, 연결어미 뒤 쉼표, 콜론 부제 제목, "~인 것이다" 종결, 영어 대명사 직역, 문두 접속사 남발 |
| 3 | [epoko77-ai/im-not-ai](https://github.com/epoko77-ai/im-not-ai) 정밀 검사 | 정량 점수(`prepare_monolith_input.py`)로 문서별 AI 티 위험도를 매기고 어휘 사전(`lexical_layer.py`)으로 어색한 낱말을 찾는다. 대구 반복("A가 아니라 B"), 종결어미 편중, 추상어 체인을 고친 뒤 검증 게이트(`verify_gates.py`)로 사실·수치·서법이 바뀌지 않았는지 원문과 대조한다 |

문서 버전: 3.5 · 기준일: 2026-12-07 · 상태: 기준선

---

## Create with by

<p align="center">
  <img src="assets/images/claude-cyber-verification-program.png" alt="Claude Cyber Verification Program" width="1200">
</p>
