---
title: VPN·Tor·프록시
document_id: NET-02
version: 3.0
status: 초안
last_reviewed: 2026-12-07
review_cycle: 3개월
tags: [opsec, vpn, tor, wireguard, pluggable-transport, traffic-analysis]
---

# VPN·Tor·프록시

## 요약

VPN과 Tor는 둘 다 "내 IP를 숨긴다"고 설명되지만 신뢰 구조가 다르다. VPN은 통신사가 보던 것을 VPN 사업자 한 곳으로 옮기는 단일 홉 터널이다. 사업자는 내 실제 IP와 목적지를 함께 보며 익명성은 그 사업자의 기록 관행과 관할권에 달려 있다. Tor는 세 개의 독립 중계 노드로 회로를 만들어 어느 한 노드도 출발지와 목적지를 함께 보지 못하게 한다. 그 대신 지연과 대역폭 비용을 치르고 진입과 출구를 함께 보는 공격자에게는 여전히 취약하다. 이 문서는 두 기술의 프로토콜 구조, 알려진 공격과 실제 사례, 통신사에 사용 사실을 숨기는 전송 방식(pluggable transport), 국내 망 환경에서의 관측 가능성을 다룬다. 터널이 끊겼을 때의 누출 경로는 [서버리스·클라우드 인프라와 계정 연결](05_서버리스-인프라와-계정-연결.md) 4장에서 따로 분석한다.

## 1. 신뢰 모델

| 관측 지점 | 직접 연결 | VPN | Tor |
|---|---|---|---|
| 통신사·공유기 | 목적지 IP, SNI, 평문 DNS | VPN 서버 IP, 트래픽 양과 시각 | 진입 노드(또는 브리지) IP, 트래픽 양과 시각 |
| 중계자 | 없음 | VPN 사업자: 실제 IP와 목적지 모두 | 진입 노드: 실제 IP만. 중간 노드: 둘 다 모름. 출구 노드: 목적지만 |
| 목적지 서버 | 실제 IP | VPN 출구 IP | Tor 출구 IP |

VPN의 핵심 가정은 "사업자가 기록하지 않고 기록을 내주지 않는다"이다. 이 가정은 기술이 아니라 운영 관행과 법적 환경으로만 확인된다. Tor의 핵심 가정은 "회로의 진입 노드와 출구 노드를 같은 공격자가 동시에 보지 않는다"이다. 이 가정은 노드 선택 알고리즘과 네트워크 규모로 확률적으로 유지된다.

## 2. VPN 프로토콜

### 2.1 WireGuard

WireGuard는 Noise 프로토콜 프레임워크의 IK 핸드셰이크를 쓰며 Curve25519, ChaCha20-Poly1305, BLAKE2s로 암호 구성을 고정한다[2]. 협상할 암호 목록이 없어서 다운그레이드 공격면이 없고 코드가 작아 검증이 쉽다. 각 피어는 정적 공개키로 식별되고 공개키마다 허용 IP 대역(AllowedIPs)이 묶인다. 이 "암호키 라우팅" 때문에 서버는 어느 공개키가 지금 어느 외부 주소에서 접속했는지 메모리에 유지해야 한다. 상용 VPN 사업자가 WireGuard를 쓰면서 무기록을 주장하려면 키를 주기적으로 바꾸고 접속이 끝난 피어의 외부 주소를 메모리에서 지우는 별도 구현이 필요하다.

WireGuard 메시지는 형식과 길이가 고정되어 있다. 핸드셰이크 시작 메시지는 148바이트, 응답은 92바이트다. 이 특징 때문에 심층 패킷 검사(DPI)는 WireGuard를 쉽게 식별한다. 사용 사실을 숨겨야 하는 망에서는 WireGuard를 그대로 쓰지 않고 TLS나 난독화 계층으로 감싼다.

### 2.2 OpenVPN과 IKEv2

OpenVPN은 TLS로 제어 채널을 만들고 별도 데이터 채널로 패킷을 실어 나른다. 설정 폭이 넓은 대신 구성 실수의 여지도 넓고 TCP 모드에서는 TCP 위에 TCP를 얹어 재전송이 겹치는 성능 문제가 생긴다. IKEv2/IPsec은 운영체제 내장 클라이언트로 쓸 수 있고 모바일 망 전환에 강하지만 고정 포트(UDP 500·4500)를 써서 차단과 식별이 쉽다.

### 2.3 무기록 주장의 검증

무기록 정책은 사고나 법적 절차가 있을 때만 실제로 시험된다. 2017년 미국 사이버 스토킹 사건에서 PureVPN은 무기록을 내세웠으나 수사기관에 제공한 접속 기록이 피의자를 특정하는 근거가 되었다[9]. 반대로 2023년 4월 스웨덴 경찰이 압수수색 영장을 들고 Mullvad 사무실을 찾았으나 가져갈 고객 데이터가 없어 빈손으로 돌아갔다고 사업자가 공개했다[10]. 사업자 선택은 외부 감사 보고서, 법적 요청 사례, 가입에 필요한 정보의 양(Mullvad는 계정 번호만 발급한다), 결제 방식으로 판단한다. 결제 기록은 무기록 정책과 무관하게 남으므로 카드로 결제한 VPN 계정은 실명에 이어진 것으로 본다.

## 3. Tor

### 3.1 회로 구성

Tor 클라이언트는 공개 디렉터리 합의 문서(consensus)에서 노드 목록을 받아 진입(guard), 중간(middle), 출구(exit) 노드를 고른다. 회로는 텔레스코핑 방식으로 한 홉씩 늘어난다. 각 홉과 ntor 핸드셰이크로 개별 세션 키를 만들고 데이터는 세 겹으로 암호화된 고정 크기 셀(514바이트)에 실려 간다[1][3]. 각 노드는 자기 층만 벗기므로 진입 노드는 사용자의 IP만, 출구 노드는 목적지만 안다.

진입 노드는 수개월 단위로 유지된다. 매 회로마다 진입 노드를 새로 고르면 시간이 지날수록 공격자 노드를 진입 노드로 고를 확률이 1에 가까워진다. 소수의 진입 노드를 오래 쓰면 그 노드가 정직한 한 공격자는 진입 위치를 차지하지 못한다. [플랫폼 선정과 격리](../03_기기와-플랫폼/01_플랫폼-선정과-격리.md)에서 Tails가 이 상태를 저장하지 않는 점을 한계로 꼽은 이유다.

### 3.2 어니언 서비스

.onion 주소(v3)는 ed25519 공개키에서 유도한 56자 문자열이다. 서비스와 클라이언트가 각자 회로를 만들어 랑데부 지점에서 만나므로 양쪽 모두 상대 IP를 모르고 출구 노드를 거치지 않는다. 주소 자체가 공개키이므로 인증서 기관 없이 서버 신원이 검증된다.

### 3.3 공격과 사례

| 공격 | 원리 | 사례·연구 |
|---|---|---|
| 트래픽 상관관계 | 진입 쪽과 출구 쪽의 패킷 시각·양을 맞춘다 | Johnson 등, CCS 2013[4] |
| 웹사이트 지문 | 진입 쪽 트래픽 모양만으로 방문 사이트를 분류한다 | Sirinam 등, CCS 2018[5] |
| 트래픽 확인 표지 | 악성 노드가 프로토콜 필드에 신호를 심어 다른 쪽 악성 노드가 확인한다 | 2014년 RELAY_EARLY 공격. Tor 프로젝트가 공격 노드를 제거하고 권고를 냈다[6] |
| 악성 출구 노드 | 평문 HTTP를 변조하거나 HTTPS를 HTTP로 낮춘다 | 2020년 대규모 악성 출구 노드 군집 보고[7] |
| 대규모 노드 투입(Sybil) | 진입·중간 노드를 대량 운영해 관측 위치를 확보한다 | 2021년 KAX17 군집 보고[8] |
| 브라우저 익스플로잇 | 브라우저 취약점으로 Tor를 거치지 않는 연결을 연다 | 2013년 Freedom Hosting, 2015년 Playpen 사건의 FBI 네트워크 조사 기법(NIT) |

브라우저 익스플로잇 계열은 Tor 프로토콜이 아니라 그 위의 애플리케이션 문제다. 이 계열에 대한 구조적 방어는 Tor 프로세스와 애플리케이션을 서로 다른 가상 머신에 나누는 Whonix의 설계다. Tor Browser의 보안 수준을 "가장 안전"으로 올리면 JavaScript와 일부 글꼴·미디어 처리가 꺼져 익스플로잇 공격면이 크게 줄어든다.

## 4. VPN과 Tor의 조합

| 구성 | 통신사가 보는 것 | 목적지가 보는 것 | 평가 |
|---|---|---|---|
| 나 → VPN → Tor | VPN 서버 | Tor 출구 | 통신사에 Tor 사용을 숨긴다. VPN 사업자는 내가 Tor를 쓴다는 사실을 안다 |
| 나 → Tor → VPN | Tor 진입 노드 | VPN 출구 | VPN 계정이 고정 신원이 되어 모든 Tor 세션을 하나로 묶는다. 쓰지 않는다 |
| 나 → 브리지 → Tor | 브리지(위장 트래픽) | Tor 출구 | 통신사에 Tor 사용을 숨기는 표준 방식 |

Tor 출구 뒤에 VPN을 붙이면 Tor 쪽에서는 매번 다른 회로를 써도 목적지 쪽에서는 늘 같은 VPN 계정과 같은 출구 IP로 보인다. 비연결성이 사라지고 VPN 사업자는 계정 결제 정보와 목적지를 함께 갖게 된다.

## 5. 사용 사실 숨기기 (pluggable transport)

공개 Tor 노드 목록은 누구나 받을 수 있으므로 통신사는 접속 IP만으로 Tor 사용을 식별한다. 브리지는 목록에 공개되지 않은 진입 노드이며 전송 방식으로 트래픽 모양을 바꾼다.

| 전송 방식 | 원리 | 특징 |
|---|---|---|
| obfs4 | 핸드셰이크부터 전체를 무작위 바이트처럼 보이게 하고 브리지 주소를 알아도 비밀값 없이는 응답하지 않는다(능동 탐지 저항) | 브리지 주소가 알려지면 IP 차단에 약하다 |
| Snowflake | 자원봉사자 브라우저의 WebRTC 연결을 임시 프록시로 쓴다 | 프록시가 계속 바뀌어 IP 차단이 어렵다. 트래픽이 화상 통화처럼 보인다[11] |
| meek | 대형 CDN 도메인으로 접속하는 것처럼 보이게 한다(도메인 프런팅) | CDN 정책 변경으로 쓸 수 있는 곳이 줄었다 |
| WebTunnel | 일반 HTTPS 웹사이트 접속처럼 보이게 한다 | 브리지 운영자가 정상 웹사이트를 함께 운영한다 |

## 6. 국내 망 환경

국내에서 VPN과 Tor 사용 자체를 금지하는 법률은 없다. 관측 측면에서는 두 가지를 알아야 한다. 첫째, 2019년 2월부터 국내 통신사는 방송통신위원회 정책에 따라 불법 사이트 차단에 TLS ClientHello의 SNI 필드 검사를 쓴다[12]. 이 방식이 동작한다는 것은 통신사 장비가 모든 HTTPS 연결의 접속 도메인 이름을 실시간으로 읽는다는 뜻이다. VPN이나 Tor를 쓰면 통신사는 SNI 대신 VPN 서버나 진입 노드만 본다. Encrypted Client Hello(ECH)가 적용된 사이트에서는 직접 연결이어도 SNI가 암호화된다.

둘째, 통신사는 가입자의 접속 기록을 통신사실확인자료로 보유하며 수사기관은 법원 허가로 이를 받는다. VPN이나 Tor를 쓰면 이 기록에 남는 상대방 주소는 VPN 서버나 진입 노드가 되고 실제 목적지는 남지 않는다. 대신 "이 시각에 이 VPN 서버에 접속했다"는 사실이 남는다. 목적지 서버 기록과 VPN 사업자 기록을 함께 확보하는 사람은 시각으로 둘을 잇는다.

회사·학교망은 관리자가 TLS 검사 프록시와 사내 인증서를 배포해 HTTPS 내용까지 볼 수 있다. 관리 대상 기기에 설치된 루트 인증서는 VPN 앱이 정상 동작하는 것처럼 보이는 동안에도 브라우저 트래픽을 열 수 있다.

## 7. 구획별 선택

| 구획 | 구성 | 근거 |
|---|---|---|
| A 실명 | 신뢰할 수 있는 유료 VPN(WireGuard) 상시. 금융·본인인증 앱만 예외 | 통신사·공용 와이파이 관측 차단. 국내 금융 서비스는 해외 IP를 차단하는 경우가 많다 |
| B 사생활 | A와 같거나 별도 VPN 계정 | 같은 VPN 계정을 A와 공유하면 사업자 기록에서 두 구획이 이어진다 |
| C 가명 | Qubes + Whonix, 필요하면 브리지 | 익스플로잇에도 실제 IP가 새지 않는 구조. 장기 진입 노드 유지 |
| D 일회용 | Tails + 브리지 | 기기에 흔적을 남기지 않는다 |

무료 VPN과 웹 프록시는 트래픽을 판매하거나 광고를 주입하는 수익 구조가 흔하다. 브라우저 확장형 "VPN"의 다수는 브라우저 트래픽만 프록시로 보내며 다른 앱의 트래픽은 그대로 나간다.

## 8. 검증 방법

- VPN 연결 상태에서 [Mullvad 연결 확인](https://mullvad.net/check)과 [browserleaks.com](https://browserleaks.com)으로 IPv4·IPv6·DNS·WebRTC 주소를 확인한다.
- 물리 인터페이스에서 `tcpdump -n -i <인터페이스>`를 켜고 VPN 서버 외의 목적지가 보이는지 확인한다. 터널을 내렸을 때의 시험은 [서버리스·클라우드 인프라와 계정 연결](05_서버리스-인프라와-계정-연결.md) 6장을 따른다.
- Tor Browser에서 [check.torproject.org](https://check.torproject.org)를 열고 회로 표시(자물쇠 옆)로 진입·중간·출구 노드를 확인한다.
- Tor Browser는 [torproject.org](https://www.torproject.org)에서 받고 배포 서명을 검증한다.

## 참고문헌

1. R. Dingledine, N. Mathewson, P. Syverson. "Tor: The Second-Generation Onion Router." USENIX Security Symposium, 2004.
2. J. A. Donenfeld. "WireGuard: Next Generation Kernel Network Tunnel." NDSS, 2017.
3. The Tor Project. "Tor Protocol Specification." spec.torproject.org.
4. A. Johnson, C. Wacek, R. Jansen, M. Sherr, P. Syverson. "Users Get Routed: Traffic Correlation on Tor by Realistic Adversaries." ACM CCS, 2013.
5. P. Sirinam, M. Imani, M. Juarez, M. Wright. "Deep Fingerprinting: Undermining Website Fingerprinting Defenses with Deep Learning." ACM CCS, 2018.
6. R. Dingledine. "Tor security advisory: 'relay early' traffic confirmation attack." Tor Project Blog, 2014-07-30.
7. nusenu. "How Malicious Tor Relays are Exploiting Users in 2020 (Part I)." 2020-08.
8. nusenu. "Is 'KAX17' performing de-anonymization Attacks against Tor Users?" 2021-11.
9. United States v. Ryan S. Lin, Criminal Complaint and Affidavit, D. Mass., 2017-10.
10. Mullvad VPN. "Mullvad VPN was subject to a search warrant. Customer data not compromised." 2023-04.
11. C. Bocovich, A. Breault, D. Fifield, Serene, X. Wang. "Snowflake, a censorship circumvention system using temporary WebRTC proxies." USENIX Security Symposium, 2024.
12. 방송통신위원회. 불법 해외사이트 차단 기능 고도화(SNI 필드 차단) 관련 발표, 2019-02.
