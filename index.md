---
layout: home
list_title: 학습 기록
---
{% assign portrait = site.static_files | where: "path", "/assets/profile.jpg" | first %}
<section class="intro" aria-labelledby="name">
  {% if portrait %}<img class="portrait" src="{{ portrait.path | relative_url }}" alt="손수경 프로필 사진" width="102" height="102">{% endif %}
  <p class="kicker">시스템 · 클라우드 보안</p>
  <h1 id="name">손수경</h1>
  <p>서버와 컨테이너에서 보안 도구가 내린 판단을 검증합니다.<br>어떤 조건에서 결과가 달라지는지 실험하고 기록합니다.</p>
  <p class="meta">성신여자대학교 융합보안공학과 · NSSEC Lab 학부연구생</p>
</section>

<section id="work">
  <h2>연구와 프로젝트</h2>
  <details open>
    <summary>소스 코드가 있으면 컨테이너 취약점 판단이 달라질까?</summary>
    <p class="meta">2026 · MobiSec 국제학술대회 · 제1저자</p>
    <p>세 애플리케이션의 취약점 6건을 두 조건에서 각각 다섯 번 평가했습니다. 이미지에서 추출한 자료를 제공했을 때 언어 모델이 판단을 보류한 비율은 46.4%였고, 소스 코드와 문서를 제공했을 때는 10.0%였습니다.</p>
    <p>총 60회 중 인용 검증을 통과한 58회를 분석했습니다. 같은 결론에도 근거가 달라졌고, 실제로 영향을 받는다고 확인된 사례가 없어 탐지 정확도는 평가할 수 없었습니다.</p>
  </details>
  <details>
    <summary>웹 공격 탐지 모델의 한글 오탐 분석</summary>
    <p class="meta">2026 · 한이음 드림업 팀장 · 공모전 장려상</p>
    <p>SecureBERT를 파인튜닝하고 오분류를 분석했습니다. 발표 자료의 오탐률 계산에서 한글 요청이 빠진 것을 발견해 팀과 공유했습니다.</p>
    <p>로컬 서버에 요청 3,870건을 보내 AI 단독 판정과 서버 최종 판정을 비교했습니다. 한글 정상 요청 270건의 오탐률은 96.67%에서 28.89%로 낮아졌지만, 특정 인코딩 공격 600건의 재현율도 67.00%에서 62.33%로 떨어져 판정 기준 재검토를 제안했습니다.</p>
  </details>
  <details>
    <summary>웹 보안 경진대회 문제 5개 출제와 운영</summary>
    <p class="meta">2025–2026 · 융보공, KoS, SEGment CTF</p>
    <p>세 대회에서 웹 문제 다섯 개를 출제했습니다. KoS와 SEGment의 네 문제는 직접 기획하고 GPT를 활용해 개발했습니다. Docker Compose로 실행 환경을 구성하고 드림핵에 파일을 올린 뒤 버그 수정까지 맡았습니다.</p>
  </details>
  <details>
    <summary>양자내성암호 전환 환경의 TLS 1.3 동적 리키잉 연구</summary>
    <p class="meta">2026 · 한국정보보호학회 하계학술대회 · 제1저자</p>
    <p>NSSEC Lab에서 TLS 1.3의 키 갱신 방식을 연구하고 실험 결과를 포스터로 발표했습니다.</p>
  </details>
</section>

<div id="posts"></div>
