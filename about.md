---
layout: base
title: 소개
permalink: /about/
description: 시스템과 클라우드 보안을 공부하는 손수경의 소개와 연구 활동, 기술 경험입니다.
---

<style>
.about-page { padding-bottom: 20px; }
.about-page .about-hero { padding: 4px 0 29px; border-bottom: 1px solid var(--line); }
.about-page .about-hero h1 { font-size: clamp(30px, 5vw, 38px); line-height: 1.32; margin: 0 0 14px; letter-spacing: -.045em; font-weight: 650; }
.about-page .about-hero p { margin-bottom: 12px; }
.about-page .about-lead { font-size: 18px; max-width: 630px; }
.about-page .about-hero .meta { margin-bottom: 0; }
.about-page .about-section { margin-top: 35px; }
.about-page .about-section h2 { font-size: 23px; line-height: 1.4; font-weight: 650; letter-spacing: -.035em; margin: 0 0 15px; }
.about-page .about-section h3 { font-size: 17px; font-weight: 650; line-height: 1.5; letter-spacing: -.02em; margin: 0 0 5px; }
.about-page .about-section p { margin: 0 0 13px; }
.about-page .about-profile { display: grid; grid-template-columns: minmax(0, 1fr) minmax(0, 1fr); gap: 14px; margin-top: 21px; }
.about-page .about-card { background: var(--soft); border: 1px solid var(--line); border-radius: 10px; padding: 16px 18px; min-width: 0; }
.about-page .about-label { color: var(--dim); font-size: 13px; margin: 0 0 3px; }
.about-page .about-card strong { display: block; font-size: 16px; font-weight: 650; line-height: 1.55; }
.about-page .about-card .meta { margin: 5px 0 0; }
.about-page .about-areas { display: grid; grid-template-columns: repeat(3, minmax(0, 1fr)); gap: 12px; }
.about-page .about-areas .about-card { padding: 15px; }
.about-page .about-areas p { font-size: 14px; color: var(--dim); margin: 0; line-height: 1.7; }
.about-page .about-timeline { list-style: none; padding: 0; margin: 0; }
.about-page .about-timeline li { display: grid; grid-template-columns: 108px minmax(0, 1fr); gap: 15px; border-top: 1px solid var(--line); padding: 16px 0; }
.about-page .about-timeline li:last-child { border-bottom: 1px solid var(--line); }
.about-page .about-timeline .about-date { font-size: 14px; color: var(--dim); font-variant-numeric: tabular-nums; padding-top: 2px; }
.about-page .about-timeline p { color: var(--dim); font-size: 14px; margin: 0; }
.about-page .about-timeline .about-links { display: flex; flex-wrap: wrap; gap: 6px 16px; margin-top: 10px; }
.about-page .about-timeline .about-links a { font-size: 14px; font-weight: 550; }
.about-page .about-skills { display: grid; grid-template-columns: minmax(0, 1fr) minmax(0, 1fr); gap: 12px; }
.about-page .about-skill-list { list-style: none; padding: 0; margin: 0; }
.about-page .about-skill-list li { margin: 0 0 7px; font-size: 14px; color: var(--dim); line-height: 1.7; }
.about-page .about-skill-list li:last-child { margin: 0; }
.about-page .about-skill-list strong { display: inline; font-size: 14px; color: var(--ink); }
.about-page .about-end { border-top: 1px solid var(--line); display: flex; justify-content: space-between; align-items: center; gap: 12px; flex-wrap: wrap; padding-top: 21px; margin-top: 35px; }
.about-page .about-end a { font-weight: 600; }
@media (max-width: 570px) {
  .about-page .about-hero { padding-bottom: 24px; }
  .about-page .about-lead { font-size: 16px; }
  .about-page .about-profile, .about-page .about-areas, .about-page .about-skills { grid-template-columns: 1fr; gap: 10px; }
  .about-page .about-section { margin-top: 28px; }
  .about-page .about-timeline li { grid-template-columns: 1fr; gap: 4px; }
}
</style>

<div class="about-page home" markdown="0">
  {% assign portrait = site.static_files | where: "path", "/assets/profile.jpg" | first %}
  <section class="about-hero intro" aria-labelledby="about-name">
    {% if portrait %}<img class="portrait" src="{{ portrait.path | relative_url }}" alt="손수경 프로필 사진" width="102" height="102">{% endif %}
    <p class="kicker">소개</p>
    <h1 id="about-name">안녕하세요, 손수경입니다.</h1>
    <p class="about-lead">서비스가 동작하는 원리와 보안 설정이 실제 운영에 미치는 영향을 이해하고 싶습니다. 보안 도구가 내린 판단의 근거를 확인하며 시스템·클라우드 보안을 공부하고 있습니다.</p>
    <p class="meta">성신여자대학교 융합보안공학과 · NSSEC Lab 학부연구생</p>
  </section>

  <div class="about-profile" aria-label="학력 및 소속">
    <div class="about-card">
      <p class="about-label">학력</p>
      <strong>성신여자대학교 융합보안공학과</strong>
      <p class="meta">2024년 입학 · 재학 중</p>
    </div>
    <div class="about-card">
      <p class="about-label">연구실</p>
      <strong>NSSEC Lab 학부연구생</strong>
      <p class="meta">2025.12 ~ 현재</p>
    </div>
  </div>

  <section class="about-section" aria-labelledby="about-story">
    <h2 id="about-story">보안에 관심을 갖게 된 계기</h2>
    <p>CTF 웹 문제를 출제하고 Docker로 실행 환경을 구성하면서 서버에 들어온 요청이 어떻게 처리되는지에 관심을 갖게 되었습니다. 학부연구생으로 컨테이너 취약점 평가와 TLS 키 갱신을 연구하며, 보안 기능이 실제 서비스 환경에서도 기대한 대로 동작하는지 확인하는 과정에 흥미를 느꼈습니다.</p>
    <p>앞으로는 정상적인 서비스 운영을 유지하면서 취약한 설정과 접근 권한을 개선하고, 반복적인 보안 점검을 자동화하는 시스템·클라우드 보안 엔지니어로 성장하고 싶습니다.</p>
  </section>

  <section class="about-section" aria-labelledby="about-interest">
    <h2 id="about-interest">관심 분야</h2>
    <div class="about-areas">
      <div class="about-card">
        <h3>시스템 보안</h3>
        <p>Linux 서버 운영, 계정 및 접근 권한 관리, 하드닝</p>
      </div>
      <div class="about-card">
        <h3>클라우드·컨테이너 보안</h3>
        <p>컨테이너 실행 환경, 이미지 취약점 평가, 인프라 보안</p>
      </div>
      <div class="about-card">
        <h3>보안 점검 자동화</h3>
        <p>설정 점검, 로그 분석, 점검 결과의 재현성과 검증</p>
      </div>
    </div>
  </section>

  <section class="about-section" aria-labelledby="about-approach">
    <h2 id="about-approach">일하는 방식</h2>
    <p><strong>결과뿐 아니라 근거를 확인합니다.</strong> 연구와 프로젝트에서 실험 조건을 정리하고, 예상과 다른 결과가 나온 경우 원인을 살펴봅니다.</p>
    <p><strong>기록을 남기고 팀과 공유합니다.</strong> GitHub와 Notion을 활용해 진행 상황, 실험 결과, 개선할 부분을 정리합니다. 한이음 팀장으로 협업 공간을 구성하고 최종 결과물을 취합했습니다.</p>
  </section>

  <section class="about-section" aria-labelledby="about-history">
    <h2 id="about-history">주요 활동</h2>
    <ol class="about-timeline">
      <li>
        <span class="about-date">2026.12</span>
        <div>
          <h3>MobiSec 2026</h3>
          <p>컨테이너 취약점 영향 평가 연구 · 제1저자 · 영어 포스터 발표 및 질의응답</p>
        </div>
      </li>
      <li>
        <span class="about-date">2026</span>
        <div>
          <h3>한이음 드림업</h3>
          <p>AI 기반 웹 공격 탐지 프로젝트 · 팀장 · SecureBERT 파인튜닝 및 오분류 분석 · 공모전 장려상</p>
        </div>
      </li>
      <li>
        <span class="about-date">2026</span>
        <div>
          <h3>한국정보보호학회 하계학술대회 (CISC-S’26)</h3>
          <p>PQC 전환 환경에서 TLS 1.3 키 갱신 구조 및 개선 방안 연구 · 제1저자</p>
        </div>
      </li>
      <li>
        <span class="about-date">2025–2026</span>
        <div>
          <h3>CTF 문제 출제 및 운영</h3>
          <p>융보공·KoS·SEGment CTF 웹 문제 총 5개 출제. KoS와 SEGment에서는 문제 기획, 개발, Dreamhack 업로드 및 버그 수정을 담당했습니다. 공개된 문제는 아래 링크에서 확인하실 수 있습니다.</p>
          <div class="about-links">
            <a href="https://dreamhack.io/wargame/challenges/2409">KoS CTF · 산중호걸(?) ↗</a>
            <a href="https://dreamhack.io/wargame/challenges/3256">SEGment CTF · Back-Office ↗</a>
          </div>
        </div>
      </li>
    </ol>
  </section>

  <section class="about-section" aria-labelledby="about-tech">
    <h2 id="about-tech">기술 및 도구</h2>
    <div class="about-skills">
      <div class="about-card">
        <h3>활용 경험</h3>
        <ul class="about-skill-list">
          <li><strong>시스템·인프라</strong>　Linux, Ubuntu, Windows Server, VMware, Docker, Docker Compose</li>
          <li><strong>개발·협업</strong>　Python, C, Git, GitHub, Notion</li>
          <li><strong>보안 분석</strong>　Burp Suite, Wireshark, Kali Linux</li>
        </ul>
      </div>
      <div class="about-card">
        <h3>기초 학습 및 실습</h3>
        <ul class="about-skill-list">
          <li><strong>인프라</strong>　Kubernetes, AWS, Azure</li>
          <li><strong>자동화·개발</strong>　Bash, SQL, FastAPI</li>
          <li><strong>보안</strong>　Trivy, ModSecurity, Nmap</li>
        </ul>
      </div>
    </div>
  </section>

  <div class="about-end">
    <a href="{{ '/' | relative_url }}#work">연구와 프로젝트 보기 →</a>
    <a href="https://github.com/handssu">GitHub ↗</a>
  </div>
</div>
