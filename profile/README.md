# 🗺️ AI 기반 일본 여행 일정 자동 생성 애플리케이션 (프로젝트명 미정)

## 📌 프로젝트 개요
사용자의 취향과 조건을 반영한 프롬프트를 바탕으로 AI가 일본 여행 스케줄을 자동으로 생성하고, 이를 Google 지도 상에 시각화하여 관리 및 공유할 수 있는 크로스 플랫폼 서비스입니다.

## 🎯 타겟 플랫폼
- Android, iOS (Mobile App)
- PC (Web Site)

## 🛠 기술 스택
- **Frontend:** Flutter (Dart)
  - State Management: Riverpod
  - Routing: go_router
  - Network: Dio
- **Backend (BaaS):** Firebase
  - Auth: Firebase Authentication (Google, Kakao, Naver Custom Auth)
  - Database: Cloud Firestore (NoSQL)
  - Serverless: Cloud Functions (AI API 호출 및 백엔드 로직 처리)
  - Storage: Cloud Storage (이미지 호스팅)
  - Hosting: Firebase Hosting (웹 버전 배포 및 Custom Domain 연결)
- **External APIs:**
  - Generative AI API (OpenAI / Gemini)
  - Google Maps Platform (Maps SDK, Places API)

## ✨ 핵심 기능 (MVP)
1. **AI 기반 여행 일정 생성**
   - 사용자 맞춤형 폼(도시, 여행 스타일, 기간 등) 제공
   - 필수 방문 장소 입력 (Google Places API를 통한 장소 진위 여부 검증)
   - 자유 텍스트 형태의 프롬프트 직접 입력 지원
2. **여행 일정 시각화 및 관리**
   - AI가 생성한 JSON 형태의 스케줄 데이터를 파싱하여 UI 리스트로 제공
   - Google Maps 상에 일자별 다른 색상의 핀(마커)으로 동선 시각화
   - 생성된 스케줄 저장 및 목록 조회 기능
3. **사용자 관리**
   - 소셜 간편 로그인 및 이메일 회원가입
   - 프로필(닉네임, 사진) 관리

## 🚀 추후 확장 기능 (v2.0)
1. **여행 커뮤니티**
   - **일반 게시판:** 여행 정보 공유 및 소통 (게시글 및 댓글 CRUD)
   - **스케줄 게시판:** 생성한 여행 일정 공유, 좋아요 기능, 타인의 일정을 내 목록으로 '불러오기(복사)' 기능
2. **일정 고도화**
   - 생성된 여행 스케줄 내 장소 추가/삭제 및 순서 편집 기능

## 🗄️ 데이터베이스 구조 (Firestore Schema Outline)
- `/users/{uid}`: 사용자 기본 정보 및 설정
- `/schedules/{scheduleId}`: 스케줄 메타데이터 및 일자별(Day) 장소 배열 데이터
- `/posts/{postId}`: 커뮤니티 게시글 및 참조된 스케줄 ID
