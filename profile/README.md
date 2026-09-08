![Agora](https://raw.githubusercontent.com/116lv-agora/.github/main/profile/assets/header.svg)

<div align="center">

**실시간 채팅과 가격 협상을 지원하는 중고거래 플랫폼**

[Backend](https://github.com/116lv-agora/backend) · [Frontend](https://github.com/116lv-agora/frontend) · [Original Project](https://github.com/sparta-spring4/Commerce-live-chat-system-Agora) · [116Lv](https://github.com/116Lv)

</div>

## 프로젝트 소개

Agora는 구매자와 판매자가 상품을 살펴보고, **채팅으로 가격을 협상한 뒤 거래와 결제로 이어갈 수 있는 중고거래 서비스**입니다. 판매자가 제안을 최종 승인하면 구매자에게 24시간 유효한 결제권을 부여하며, 결제 이후 판매자 정산과 후기 작성까지 연결합니다.

2026년 6월 22일부터 7월 3일까지 풀스택 4인 팀으로 개발했습니다. 팀은 상품 CRUD에 더해 검색 캐싱, 선착순 쿠폰, 실시간 협상과 결제처럼 요청이 겹칠 수 있는 기능을 다루었습니다.

### 주요 기능

| 영역 | 서비스에서 제공하는 기능 |
| --- | --- |
| 회원·상품 | JWT 로그인, 마이페이지, 상품 등록·검색·조회·찜과 이미지 업로드 |
| 채팅·협상 | 실시간 1:1 채팅, 가격 제안·수락·취소, 응답 기한 연장 |
| 거래·결제 | 거래 상태 관리, PortOne 결제 검증·웹훅, 판매자 정산 |
| 쿠폰·검색 | 선착순 쿠폰과 개인 발급, 검색 캐싱과 인기 검색어 |
| 후기·신고 | 거래 후기와 스마일 점수, 사용자·상품 신고 |
| 관리자 | 전용 계정과 권한, 사용자·상품·쿠폰·신고·승인 요청 관리 |

### 채팅에서 거래까지

상품 탐색 → 1:1 채팅 → 가격 제안 → 판매자 승인 → 구매자 결제 → 거래 내역과 후기 확인으로 이어집니다. 팀이 구현한 실제 화면 흐름은 아래에서 확인할 수 있습니다.

![채팅에서 협상과 결제로 이어지는 화면](https://raw.githubusercontent.com/sparta-spring4/Commerce-live-chat-system-Agora/dev/docs/screenshots/chat_nego_flow.gif)

## 내가 맡은 역할

**팀장으로 참여하여 관리자·사용자 계정 분리와 후기·거래 목록 API를 담당했습니다.** 인증·마켓플레이스·채팅·결제·관리자 화면도 구현하면서 백엔드 기능을 사용자의 이용 흐름에 연결했습니다.

### 사용자와 관리자의 인증 영역을 분리했습니다

단순히 화면에서 메뉴를 숨기는 방식에 머무르지 않고 계정 모델, 인증 주체와 JWT의 계정 유형을 분리했습니다. 요청 경로와 토큰의 유형을 함께 확인하여 사용자와 관리자가 서로의 API 영역에 접근하지 못하도록 구성했습니다.

토큰 만료·서명 오류와 계정 상태에 따라 인증 실패를 처리하고, JWT 검증과 인증 필터의 정상·오류 흐름을 테스트하도록 작성했습니다.

### 거래 이후의 조회와 후기 흐름을 연결했습니다

거래 목록과 후기 API를 담당하고 화면에서 해당 정보를 사용할 수 있도록 연결했습니다. 거래를 진행하는 화면뿐 아니라 완료 이후의 내역과 후기를 확인하는 이용 과정도 함께 다뤘습니다.

### 여러 도메인의 API를 하나의 화면 흐름으로 연결했습니다

인증·상품·채팅·결제·관리자 화면을 구현하면서 팀원들과 요청·응답과 상태 변화를 확인했습니다. 개별 기능의 완료 여부와 함께 사용자가 이동하는 흐름에서 화면과 서버가 맞게 동작하는지를 살폈습니다. 이미지 저장을 위한 S3 연동과 EC2·Docker Compose 배포에도 참여했습니다.

### 팀의 진행 상황을 공유하며 프로젝트를 마무리했습니다

기획·분석과 진행 계획을 팀원들과 함께 정리하고 작업 상황과 어려움을 확인했습니다. 진행 중 힘들어하는 팀원을 독려하며 프로젝트를 함께 마무리했습니다.

## 팀의 기술적 도전과 상세 자료

검색 캐싱과 인기 검색어 관리, 네고 수락 경쟁 조건, 선착순 쿠폰, 결제·정산은 팀 전체가 나누어 구현한 영역입니다. 각 기능의 담당자와 성능 측정 조건은 원본 자료에서 확인할 수 있습니다.

- [원본 README: 팀 구성·전체 기능·기술 챌린지·화면](https://github.com/sparta-spring4/Commerce-live-chat-system-Agora#readme)
- [GitHub Wiki: 서비스 정책·설계·API·ERD](https://github.com/sparta-spring4/Commerce-live-chat-system-Agora/wiki)

## 기술 구성

Java 21 · Spring Boot · Spring Security · JPA · MySQL · Redis · WebSocket/STOMP · React · Docker Compose · AWS

## 저장소

| 저장소 | 내용 |
| --- | --- |
| [backend](https://github.com/116lv-agora/backend) | 서버 코드, 테스트, 원본 이력과 실행 안내 |
| [frontend](https://github.com/116lv-agora/frontend) | 서비스 화면, 클라이언트 코드와 실행 안내 |
| [원본 프로젝트](https://github.com/sparta-spring4/Commerce-live-chat-system-Agora) | 팀 역할, 전체 기능, 설계와 협업 기록 |

---

<sub>팀 프로젝트 종료 후 116Lv가 정리한 개인 포트폴리오입니다. 팀의 공식 조직을 대체하지 않습니다. 팀 전체 기능과 개인 담당을 구분하며, 협업 기록은 원본 저장소에 보존되어 있습니다.</sub>
