---
layout: works-single
title: 공전소 (공기업 전산직 연구소)
lang: ko
order: 1
permalink: /ko/works/gongjeonso
category: 진행중인 프로젝트
category_slug: on-going-projects
image: assets/img/works/gongjeonso/gongjeonso-thumb.png
short_description: 공기업 전산직 채용 공고와 IT 이슈, 면접 문항을 매일 자동으로 채우는 정적 사이트

full_image: assets/img/works/gongjeonso/gongjeonso-thumb.png
gallery:
  - assets/img/works/gongjeonso/gongjeonso-db.png
  - assets/img/works/gongjeonso/gongjeonso-issue.png
info:
  - label: 기간
    value: 2026.11 ~ 운영 중 (1인 개발)
  - label: Frontend
    value: HTML, CSS, Vanilla JS (프레임워크 없음, 외부 CDN 없음)
  - label: Build
    value: Python 정적 생성기 8,200줄, 검사 스크립트 2,471줄
  - label: Infra
    value: GitHub Actions, Vercel, Supabase (Postgres), Google Analytics 4
  - label: 데이터
    value: JSON 5종 (공고, 이슈, 면접 Q&A, 인성면접, 기업 DB)

description1:
  show: yes
  title: 프로젝트 소개
  text1: >
    공기업 전산직을 준비하면서 채용 공고와 면접 준비를 매번 다른 곳에서 찾아야 하는 게 불편해 만든 사이트다. 접수 중인 공고, 그날의 공공 IT 이슈, 기술면접과 인성면접 문항, 기관별 채용 요건을 한 페이지 네 탭에 모았다.
    <br/><br/>
    기획, 데이터 수집, 화면, 배포, 운영까지 혼자 했다. 서버 없이 정적 파일로 뜨고, 매일 자정에 공고와 이슈가 새로 붙는다.
    <br/><br/>
    <a href="https://gongjeonso.vercel.app/" target="_blank">🌐 gongjeonso.vercel.app</a>
  text2: >
    <strong>화면</strong><br/>
    크림(#FAF8F4) 바탕에 테라코타(#B4552F) 포인트, 여백 위주로 짰다. 도해는 빌드할 때 SVG로 그려 넣어 이미지 파일 없이 첫 화면이 그려지고, 기본, 다크, 계절 테마(봄, 여름, 가을, 크리스마스)는 색 토큰만 갈아 끼운다.
    <br/><br/>
    <strong>규모</strong><br/>
    빌드 스크립트 8,200줄, 검사 스크립트 2,471줄, 화면 점검 스크립트 14개. 기술면접 84문항, 인성면접 26문항, 기업 66곳을 담고 이슈는 하루 최대 15건씩 쌓인다.

description2:
  show: yes
  title: 주요 기능
  text1: >
    <strong>채용공고</strong><br/>
    잡알리오 공개 API에서 전산·IT 공고만 골라 매일 가져온다. 마감이 지난 공고는 빼고 D-day를 다시 계산하며, 기관, 고용형태, 근무지, 마감으로 걸러 본다. 내 조건(구분, 고용형태, 지역, 정보처리기사 유무, 관심 스택)을 저장해 두면 다음 방문에도 그 조건으로 걸러 보여 준다.
    <br/><br/>
    <strong>IT 이슈</strong><br/>
    그날의 공공 IT, 보안 기사를 최대 15건 정리하고 최근 7일과 같은 사건은 빼고 고른다. 이슈마다 배경, 문제, 결론으로 이어지는 해설, PT 면접장 판서(도해, 핵심 3개, 한 줄 결론), PT와 기술, 인성 예상 질문의 모범 답안을 붙였다. 오늘 포함 최근 30일은 날짜를 골라 다시 본다.
  text2: >
    <strong>기술면접 84문항</strong><br/>
    DB, 보안, 네트워크, Java·Spring, 장애와 DR 등 10개 분야로 나눠 두고 두괄식 3줄 답변, 용어 풀이, 꼬리질문 3개와 모범 답안을 접었다 펼친다. 사람이 정리한 문항 뒤로 매일 3문항씩 자동으로 쌓인다.
    <br/><br/>
    <strong>인성면접 26문항</strong><br/>
    공직윤리, 갈등과 협업, 문제해결과 실패, 지원동기, 보안의식 다섯 분류. 답변 구조를 결론부터 쓰게 만들었다.
    <br/><br/>
    <strong>전산직 공기업 DB 66곳</strong><br/>
    기관마다 자격증 요건, 필기와 코테 방식, 면접 단계를 카드로 정리하고 세 줄 필터로 좁힌다. 지금 접수 중인 기관은 배지로 알려 주고 그 공고로 바로 넘어간다. 공고문에 없는 값은 지어내지 않고 비워 둔다.

description3:
  title: 설계 결정
  githubgist_url: https://gongjeonso.vercel.app/
  text1: 🌐 gongjeonso.vercel.app
  text2: >
    <strong>서버를 두지 않았다</strong><br/>
    데이터는 JSON 5개 파일이고 빌드 스크립트가 이를 HTML로 굽는다. 자동화가 JSON과 HTML을 함께 커밋하면 Vercel이 배포한다. 1인 운영에서 서버와 DB는 요금과 장애 지점만 늘린다고 봤다. 숫자가 필요한 좋아요와 방문자만 Supabase에 두고, 테이블 직접 쓰기는 막아 둔 채 RPC 두 개로만 값을 바꾼다.
    <br/><br/>
    <strong>생성 결과가 검사를 통과해야 커밋된다</strong><br/>
    외부 AI로 만들고 바로 내보내면 틀린 값이 그대로 페이지가 된다. 응답 스키마를 고정하고, 최근 7일과 같은 사건, 기존과 겹치는 문항을 걸러 내고, 그래도 형식이 틀리면 기존 데이터를 그대로 둔다. 빌드 검사(verify.py)는 태그, 색 대비, SVG 좌표, 개인정보 노출, 제목과 요약의 실제 표시 폭까지 본다. 하나라도 걸리면 커밋을 멈추므로 직전 페이지가 남는다.
    <br/><br/>
    <strong>첫 화면 11.8MB를 0.8MB로 줄였다</strong><br/>
    PT 판서 그림 한 장을 이슈 상세 126곳에 base64로 복사해 넣어 6.5MB를 차지했고, 지난 이슈와 기업 DB, 면접 문항이 모두 한 파일에 들어 있었다. 구글 서치콘솔이 11MB 페이지를 읽지 못한 것이 계기였다. 그림은 파일 하나로 빼고, 첫 화면 밖의 내용은 조각 파일로 나눠 화면이 뜰 때 원래 자리에 붙인다. 다시 부풀면 빌드가 1MB에서 경고하고 1.5MB를 넘으면 실패한다.
    <br/><br/>
    <strong>사람 눈 대신 스크립트로 확인한다</strong><br/>
    화면이 제대로 그려졌는지는 14개 점검 스크립트가 헤드리스 브라우저로 확인한다. 탭 배치, 필터 조합, 딥링크, 다크 모드 대비, 320px부터의 가로 넘침까지 재고, 실패하면 배포 전에 멈춘다. 스크린샷을 눈으로 보는 일은 그 위에서만 한다.
---
