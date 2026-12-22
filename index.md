---
layout: base
---
<div class="home" markdown="0">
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
    <summary>LLM-Based Container Vulnerability Assessment With and Without Application Source Code: A Case Study</summary>
    <p class="meta">2026 · MobiSec 국제학술대회 · 제1저자</p>
    <p><strong>소스 코드가 있으면 컨테이너 취약점 판단이 달라질까?</strong></p>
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
    <summary>PQC 전환 환경에서 TLS 1.3 동적 리키잉(Rekeying)의 구조적 한계와 개선 방안</summary>
    <p class="meta">2026 한국정보보호학회 하계학술대회(CISC-S’26) · 제1저자 · 포스터 발표</p>
    <p><strong>연구 질문</strong><br>양자내성암호(PQC)를 도입한 서비스에서 연결이 오래 유지된다면, 언제 새로 키를 교환해야 할까요? 첫 연결을 맺을 때와 연결을 유지하면서 키를 갱신할 때를 나누어 살펴봤습니다.</p>
    <p><strong>분석</strong><br>연구에서는 세션 키가 노출된 뒤에도 이후 통신의 보안을 회복할 수 있는 성질인 사후 손상 안전성(PCS)에 주목했습니다. TLS 1.3의 기본 키 갱신과 새로 키를 교환하는 방식의 차이를 이 관점에서 비교했습니다.</p>
    <p><strong>제안한 모델</strong><br>기존 서비스에 적용할 수 있도록 애플리케이션과 TLS 계층 사이에 미들웨어를 두는 방식을 제안했습니다. 미들웨어는 연결이 유지된 시간과 누적 전송량을 확인합니다. 미리 정한 갱신 기준에 도달하면 기존 연결을 안전하게 종료하고 새 하이브리드 핸드셰이크를 시작하도록 합니다.</p>
    <p><strong>운영에서 고려할 점</strong><br>전체 핸드셰이크를 다시 수행하면 연산량과 통신량이 늘고, 재연결 중 서비스가 잠시 끊길 수 있습니다. 따라서 갱신 주기를 정할 때는 서비스가 허용하는 중단 시간도 함께 고려해야 합니다.</p>
  </details>
</section>

</div>
