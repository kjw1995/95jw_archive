---
title: "Network"
date: 2025-12-17
weight: 6
sidebar:
  open: false
---

네트워크의 기본 구조부터 계층별 동작, 데이터가 오가는 전체 흐름, 무선 랜과 HTTP까지 다룹니다.

---

## 기초

| 주제 | 설명 |
|:-----|:-----|
| [네트워크의 구조](01-network-basics) | 회선 공유, 패킷, 대역폭·처리량·지연 |
| [비트와 바이트](02-bit-and-byte) | 진법, 문자 인코딩, 비트 연산 |
| [LAN과 WAN](03-lan-and-wan) | 범위와 운영 주체, MAN과 PAN |

## LAN 구성

| 주제 | 설명 |
|:-----|:-----|
| [가정에서의 LAN 구성](04-home-lan-configuration) | ISP 회선, 공유기, NAT, DHCP |
| [회사에서의 LAN 구성](05-office-lan-configuration) | DMZ, 서버 배치, 사내 망 설계 |

## 프로토콜과 계층 모델

| 주제 | 설명 |
|:-----|:-----|
| [네트워크의 규칙 - 프로토콜](06-network-protocol) | 표준화와 RFC, 프로토콜 스택 |
| [OSI 모델과 TCP/IP 모델](07-osi-tcpip-model) | 계층을 나누는 이유, 7계층과 4계층, PDU |
| [캡슐화와 역캡슐화](08-encapsulation-decapsulation) | 계층별 헤더, MTU와 MSS, VPN |

## 물리 계층

| 주제 | 설명 |
|:-----|:-----|
| [물리 계층의 역할과 랜 카드의 구조](09-physical-layer-nic) | 아날로그·디지털 신호, 라인 코딩, 랜 카드 |
| [케이블의 종류와 구조](10-cable-types-structure) | 트위스트 페어, 카테고리, RJ-45, 광케이블 |
| [리피터와 허브의 구조](11-repeater-hub) | 신호 재생, 충돌과 CSMA/CD |

## 데이터 링크 계층

| 주제 | 설명 |
|:-----|:-----|
| [데이터 링크 계층의 역할과 이더넷](12-datalink-layer-ethernet) | 이더넷 프레임, FCS, 매체 접근 |
| [MAC 주소의 구조](13-mac-address-structure) | 48비트 구조, 주소 종류, ARP |
| [스위치의 구조](14-switch-structure) | MAC 주소 표, 학습과 전달, STP |
| [데이터가 케이블에서 충돌하지 않는 구조](15-collision-free-structure) | 전이중, 자동 협상, 충돌·브로드캐스트 도메인 |
| [이더넷의 종류와 특징](16-ethernet-types-features) | 명명 규칙, 속도별 규격, 카테고리 대응 |

## 네트워크 계층

| 주제 | 설명 |
|:-----|:-----|
| [네트워크 계층의 역할](17-network-layer-role) | IP, 라우팅, TTL과 ICMP |
| [IP 주소의 구조](18-ip-address-structure) | 네트워크·호스트 부분, 공인·사설 주소, IPv6 |
| [IP 주소의 클래스 구조](19-ip-address-class) | A~E 클래스, 클래스리스 |
| [네트워크 주소와 브로드캐스트 주소의 구조](20-network-broadcast-address) | 주소 계산, 두 가지 브로드캐스트 |
| [서브넷의 구조와 서브넷팅](21-subnet-structure) | 서브넷 마스크, 프리픽스, VLSM |
| [라우터의 구조와 라우팅](22-router-structure) | 기본 게이트웨이, 라우팅 표, 정적·동적 라우팅 |

## 전송 계층

| 주제 | 설명 |
|:-----|:-----|
| [전송 계층의 역할](23-transport-layer-role) | 포트 다중화, 연결형·비연결형, 흐름·혼잡 제어 |
| [TCP의 구조](24-tcp-structure) | TCP 헤더, 연결 수립과 해제, 상태 전이 |
| [일련번호와 확인 응답 번호의 구조](25-sequence-ack-number) | 번호 계산, 재전송, 창 |
| [포트 번호의 구조](26-port-number-structure) | 포트 범위, 소켓, 임시 포트 |
| [UDP의 구조](27-udp-structure) | UDP 헤더, 브로드캐스트와 멀티캐스트 |

## 응용 계층

| 주제 | 설명 |
|:-----|:-----|
| [응용 계층의 역할](28-application-layer-role) | 클라이언트와 서버, 응용 메시지 |
| [웹 서버의 구조](29-web-server-structure) | URL, HTTP 요청과 응답, 캐시 |
| [DNS 서버의 구조](30-dns-server-structure) | 도메인 계층, 리소스 레코드, 이름 해석 |
| [메일 서버의 구조 (SMTP와 POP3)](31-mail-server-structure) | SMTP, POP3, IMAP, MIME |

## 데이터 전달의 전체 흐름

| 주제 | 설명 |
|:-----|:-----|
| [랜카드에서의 데이터 전달과 처리](32-network-card-data-transfer) | 계층별 캡슐화, 다음 홉, 신호 변환 |
| [스위치와 라우터에서의 데이터 전달과 처리](33-switch-router-data-transfer) | 장비별 동작, 구간별 헤더 변화, NAT |
| [웹 서버에서의 데이터 전달과 처리](34-web-server-data-processing) | 역캡슐화, 소켓, 동시 연결 |

## 무선 랜

| 주제 | 설명 |
|:-----|:-----|
| [무선 랜의 구조](35-wireless-lan-structure) | 인프라스트럭처 방식, 802.11 규격, CSMA/CA |
| [SSID의 구조](36-ssid-structure) | SSID와 BSSID, 비콘, 채널 계획, 로밍 |

## HTTP

| 주제 | 설명 |
|:-----|:-----|
| [HTTP](http/) | HTTP 기본, 메서드, 상태 코드, 헤더와 캐시 |
