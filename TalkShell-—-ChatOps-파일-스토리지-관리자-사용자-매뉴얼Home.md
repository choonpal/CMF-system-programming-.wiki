<h1>0. 이 프로그램은 무엇인가요?</h1>
<p>UFMS는 <strong>터미널(명령어 기반 화면)에서 작동하는 파일 스토리지 관리 프로그램</strong>입니다.</p>
<p>가장 큰 특징은 팀원들과 <strong>채팅으로 논의하고 승인</strong>하며, 정해진 <strong>정책(규칙)에 따라 파일을 안전하게 정리</strong>하는 것입니다. 모든 작업은 다음과 같은 안전한 절차를 따릅니다.</p>
<ol>
<li>정리 전에 <strong>예상 결과(드라이런)를 미리 확인</strong>합니다.</li>
<li>채팅창에서 <strong>여러 명(예: N명 중 2명)의 승인</strong>을 받아야만 합니다.</li>
<li>승인이 완료되면 파일 정리가 **안전하게 적용(커밋)**됩니다.</li>
<li>모든 작업은 <strong>스냅샷(복구 시점)으로 기록</strong>되어 언제든 이전 상태로 돌아갈 수 있습니다.</li>
</ol>
<p><a href="https://www.notion.so/2a9b9a814b5b80e8a4b5ca1a9fabde4b?pvs=21">이 서비스가 왜 혁신적인가?</a></p>
<hr>
<h1>1. 설치와 실행 — 처음 사용자를 위해</h1>
<h3># 테스트 환경 준비</h3>
<pre><code class="language-bash">bash scripts/dev/reset_repo.sh
</code></pre>
<h3># 프로그램 빌드 (설치)</h3>
<pre><code class="language-bash">make shared &amp;&amp; make server &amp;&amp; make agent &amp;&amp; make client
</code></pre>
<h3># 프로그램 실행 (터미널 3개 필요)</h3>
<p>UFMS를 사용하려면 3개의 터미널 창이 각각 필요합니다.</p>
<ol>
<li><strong>(터미널 1)</strong> <strong>서버 실행</strong><code>bash ./build/ufms_server</code></li>
<li><strong>(터미널 2)</strong> <strong>에이전트(작업 수행 도구) 실행</strong><code>bash ./build/ufms_agent</code></li>
<li><strong>(터미널 3)</strong> <strong>사용자 화면(TUI) 실행</strong><code>bash ./build/ufms_client</code></li>
</ol>
<p>사용자 화면(TUI)은 크게 3 영역으로 나뉩니다:</p>
<ul>
<li><strong>F1:</strong> 디렉토리 트리 (폴더 구조)</li>
<li><strong>F2:</strong> 채팅 및 작업 기록</li>
<li><strong>F3:</strong> 명령어 입력창</li>
</ul>
<hr>
<h1>2. 화면 구조와 이동 — cd가 기본</h1>
<p>폴더(디렉토리) 이동은 <strong><code>cd</code> 명령어</strong>를 기본으로 사용합니다.</p>
<ul>
<li><code>cd ~/downloads</code> — ‘downloads’ 폴더로 이동합니다.</li>
<li><code>cd ..</code> — 상위 폴더로 이동합니다.</li>
<li><code>cd -</code> — 바로 직전에 있었던 폴더로 이동합니다.</li>
<li><code>cd ~</code> — 홈 폴더로 이동합니다.</li>
<li><code>cd ./2024</code> — 현재 폴더 내의 ‘2024’ 폴더로 이동합니다.</li>
</ul>
<p>이동하면 화면 하단 **상태바의 ‘CWD’ (현재 작업 경로)**가 바뀌며, 이 경로가 다음 명령어의 기준이 됩니다.</p>
<h3>보조 키</h3>
<ul>
<li><strong>↑ / ↓</strong> : 위아래 행 이동</li>
<li><strong>Enter</strong> 또는 <strong>→</strong> : 하위 폴더 진입</li>
<li><strong>←</strong> : 상위 폴더로 이동</li>
<li>(고급) Vim 편집기 방식의 키(h/j/k/l, gg, G)도 지원합니다.</li>
</ul>
<hr>
<h1>3. 입력창 한 줄로 채팅과 명령을 모두 처리</h1>
<p>모든 입력은 화면 맨 아래 **한 줄짜리 입력창(F3)**에서 처리합니다. 헷갈리지 않도록 정해진 규칙에 따라 채팅과 명령어를 구분합니다.</p>
<h3>3.1 구분 규칙 — 쉽게 기억하는 3가지</h3>
<ol>
<li><strong><code>/</code> (슬래시)로 시작</strong>하면 → <strong>명령어</strong>로 인식합니다.</li>
<li><code>cd</code>, <code>help</code>처럼 <strong>미리 정해진 키워드</strong>로 시작하면 → <strong>명령어</strong>로 인식합니다.</li>
<li><strong>그 외 모든 입력</strong>은 → <strong>채팅</strong> 메시지로 전송됩니다.</li>
</ol>
<p>입력창 앞의 **안내 표시(프롬프트)**를 보면 현재 어떤 모드인지 바로 알 수 있습니다.</p>
<ul>
<li><code>[Cmd] &gt; ...</code> : 명령어 모드</li>
<li><code>[Chat @ #job-77] &gt; ...</code> : 채팅 모드</li>
<li><code>[ASK: job-77] &gt; ...</code> : 시스템의 질문(ASK)에 답변 대기 중</li>
</ul>
<h3>3.2 예시</h3>
<ul>
<li><code>cd ~/downloads</code> → <strong>명령어</strong>: ‘downloads’ 폴더로 이동</li>
<li><code>/policy simulate &quot;atime&gt;90d under .&quot;</code> → <strong>명령어</strong>: 예상 결과 미리보기(드라이런) 실행</li>
<li><code>오늘 3시에 커밋할까?</code> → <strong>채팅</strong>: 현재 채널로 메시지 전송</li>
<li><code>#ops 내일 시연 준비 ㄱ</code> → <strong>채팅</strong>: <code>#ops</code> 채널로 메시지 강제 전송</li>
<li><code>@민수 /approve</code> → <strong>채팅</strong>: <code>@민수</code>를 언급하며 <code>/approve</code>라는 텍스트를 전송 (명령어 아님)</li>
<li><code>/approve</code> → <strong>명령어</strong>: 현재 활성화된 작업(job)에 대해 승인</li>
</ul>
<h3>3.3 ASK 빠른 응답</h3>
<p>오른쪽 채팅/작업 기록(F2) 창에 <strong>[ASK] 1) 예 2) 아니오</strong> 와 같은 선택지가 나타날 때가 있습니다.</p>
<ul>
<li>이때는 입력창에 <strong>숫자( <code>1</code> 또는 <code>2</code> 등)만 입력하고 Enter</strong>를 누르면 바로 응답이 전송됩니다.</li>
<li><code>/choose 2</code> 처럼 명령어로 입력하는 것도 가능합니다.</li>
<li>(주의) 시스템의 질문(ASK)이 활성화되어 있지 않을 때 숫자를 입력하면 일반 채팅으로 전송됩니다. 입력창 앞의 <strong>[ASK: job-XX] 표시</strong>를 꼭 확인하세요.</li>
</ul>
<h3>3.4 입력 모드 고정하기 (토글)</h3>
<ul>
<li><strong>F3</strong> : 입력창으로 포커스(활성화) 이동</li>
<li><strong>Alt + /</strong> : <strong>명령 모드 고정</strong> (안내 표시가 항상 <code>[Cmd]</code>가 됨)</li>
<li><strong>Alt + c</strong> : <strong>채팅 모드 고정</strong> (안내 표시가 항상 <code>[Chat @ ...]</code>가 됨)</li>
<li>(안전장치) 모드가 고정된 상태에서도, <strong>’3.1 구분 규칙’은 동일하게 적용</strong>됩니다. (예: 명령 모드가 고정된 상태여도 <code>/</code> 없이 입력하면 채팅으로 나감) 따라서 실수로 잘못 입력하는 것을 방지해 줍니다.</li>
</ul>
<h3>3.5 편집 및 입력 기록</h3>
<ul>
<li><strong>↑ / ↓</strong> : <strong>이전 입력 기록 보기</strong> (명령어/채팅 모두 포함)</li>
<li><strong>Ctrl + Enter</strong> : <strong>여러 줄 채팅 입력</strong></li>
<li><strong>Esc</strong> : <strong>현재 입력 내용 지우기</strong></li>
<li><strong>Tab / Shift + Tab</strong> : <strong>상단 탭(F1, F2, F3 영역) 간 이동</strong></li>
</ul>
<h3>3.6 실수 방지 안전장치</h3>
<ul>
<li><code>cd</code>와 같은 <strong>내장 명령어 키워드는 절대 채팅으로 전송되지 않습니다.</strong></li>
<li><code>/approve</code> (승인) 같은 중요 명령은 <strong>‘job-77에 승인할까요? (y/N)’</strong> 처럼 짧은 확인 질문이 나타날 수 있습니다.</li>
<li>가장 좋은 예방책은 <strong>입력창 앞의 안내 표시([Cmd] 또는 [Chat])를 확인</strong>하는 습관입니다. 이것만 봐도 90%의 실수를 막을 수 있습니다.</li>
</ul>
<hr>
<h1>4. 채널·자동 전환·핀(고정)</h1>
<h3>4.1 채널 종류</h3>
<ul>
<li><code>#ops</code> : <strong>기본 운영 채널</strong></li>
<li><code>#job-77</code> : <strong>특정 작업 채널</strong> (작업 진행, 시스템 질문[ASK], 결과가 표시됨)</li>
<li><code>#path:/...</code> : <strong>경로별 대화 채널</strong> (특정 파일이나 폴더에 대한 대화)</li>
</ul>
<h3>4.2 자동 전환과 생성</h3>
<ul>
<li>**자동 따라가기(Auto-Follow) 켜짐~~(ON) 상태~~**에서 <code>cd</code> 명령어로 폴더를 바꾸면, 해당 폴더에 대한 채널이 있을 경우 <strong>채팅창(F2)도 그 채널로 자동 전환</strong>됩니다.</li>
<li>만약 채널이 없다면, 현재 채팅 채널을 유지한 채 화면 상단에 <strong>‘스레드 없음 —</strong> <code>n</code><strong>으로 생성’</strong> 같은 <strong>알림 메시지</strong>가 잠시 뜹니다.</li>
<li><strong>p 키</strong> : <strong>핀(채널 고정) 기능</strong>을 켜고 끌 수 있습니다. 핀으로 고정된 상태에서는 <code>cd</code>로 폴더를 옮겨도 오른쪽 채팅창은 바뀌지 않습니다.</li>
</ul>
<h3>4.3 메시지 전송 위치 (라우팅)</h3>
<ul>
<li>시스템이 보내는 알림(질문, 완료, 오류 등)은 관련된 **‘작업 채널’**과 **‘경로 채널’**에 <strong>동시에 게시</strong>됩니다.</li>
<li>사용자가 채팅 입력 시 <strong><code>#채널명 안녕하세요</code></strong> 처럼 입력하면, 현재 보고 있는 채널과 상관없이 <strong>해당 채널로 메시지를 보낼 수 있습니다.</strong></li>
</ul>
<hr>
<h1>5. 핵심 작업 흐름 (워크플로우)</h1>
<h3>5.1 스캔과 예상 결과 미리보기 (드라이런)</h3>
<ol>
<li>원하는 폴더로 이동합니다.</li>
</ol>
<blockquote>
<p><code>cd ~/downloads</code></p>
</blockquote>
<ol start="2">
<li>정책(규칙)을 적용했을 때의 예상 결과를 미리 봅니다 (드라이런).</li>
</ol>
<blockquote>
<p><code>/policy simulate &quot;atime&gt;90d under .&quot;</code>
<em>(예: “90일 이상 접근 안 한 파일(atime&gt;90d)을 현재(.) 폴더 밑에서 찾아라”)</em></p>
</blockquote>
<ul>
<li>오른쪽 **작업 채널(#job-XX)**에 진행률과 <strong>변경될 내역(diff) 요약</strong>이 실시간으로 표시됩니다.</li>
</ul>
<h3>5.2 승인과 적용 (커밋)</h3>
<ol>
<li>예상 결과를 확인 후, 내가 먼저 승인합니다.</li>
</ol>
<blockquote>
<p><code>/approve</code></p>
</blockquote>
<ol start="2">
<li>(팀원) 다른 팀원도 승인하여 (예: 총 2표) 조건이 충족되면, 파일 정리가 **자동으로 시작(커밋)**됩니다.</li>
</ol>
<blockquote>
<p><code>/approve</code></p>
</blockquote>
<ul>
<li>진행률 막대가 표시되고, 작업이 끝나면 <strong>[OK] 완료: 절감 8.2GB</strong> 와 같은 결과 메시지가 나타납니다.</li>
</ul>
<h3>5.3 스냅샷과 복원</h3>
<ul>
<li><strong>복구 시점(스냅샷) 만들기</strong> (메모: ‘정리 작업 완료 후’)</li>
</ul>
<blockquote>
<p><code>/snapshot create --note &quot;post-cleanup&quot;</code></p>
</blockquote>
<ul>
<li><strong>스냅샷 목록 보기</strong></li>
</ul>
<blockquote>
<p><code>/snapshot list</code></p>
</blockquote>
<ul>
<li><strong>특정 스냅샷으로 복원하기</strong> (예: 23번)</li>
</ul>
<blockquote>
<p><code>/snapshot restore 23</code>
<em>(기본적으로 변경된 부분만 복원합니다.)</em></p>
</blockquote>
<hr>
<h1>6. 정책(규칙) 동작 요약</h1>
<ul>
<li><strong>오래된 파일 (예: atime&gt;90d)</strong>
<ul>
<li>미리보기(드라이런) 목록 확인 후, 적용(커밋) 시 **<code>.ufms/quarantine/</code> (격리 폴더)**로 이동됩니다. (바로 삭제되지 않습니다.)</li>
</ul>
</li>
<li><strong>중복 파일 (duplicate)</strong>
<ul>
<li>동일한 파일(고유값 기준) 중 1개만 남기고, 나머지는 <strong>연결(링크)로 만들거나 제거</strong>합니다.</li>
</ul>
</li>
<li><strong>깨진 링크 (broken symlink)</strong>
<ul>
<li>시스템이 <strong>[ASK] 1) 삭제할까요? 2) 다른 대상으로 다시 연결할까요?</strong> 라고 질문합니다. 숫자로 답변하면 됩니다.</li>
</ul>
</li>
<li><strong>충돌 (conflict)</strong>
<ul>
<li>파일 충돌 시 <strong>[ASK] 1) 기존 것 유지 2) 새것으로 덮어쓰기 3) 둘 다 보관</strong> 중 선택할 수 있습니다.</li>
</ul>
</li>
</ul>
<hr>
<h1>7. 주요 명령어 요약 (치트시트)</h1>

명령어 | 설명 | 예시
-- | -- | --
cd <path> | 디렉토리(폴더)를 이동합니다. | cd ~/downloads, cd .., cd -
/policy simulate "<rule> under <path>" | 정책(규칙)의 예상 결과를 미리 봅니다. | /policy simulate "atime>90d under ."
/approve | 현재 활성화된 작업(Job)을 승인합니다. | /approve
/snapshot create --note "..." | 현재 상태를 스냅샷(복구 시점)으로 만듭니다. | /snapshot create --note "post-cleanup"
/snapshot list | 스냅샷 목록을 봅니다. | /snapshot list
/snapshot restore <id> | 특정 ID의 스냅샷으로 복원합니다. | /snapshot restore 23
#채널명 메시지 | 해당 채널로 바로 채팅을 전송합니다. | #ops 오늘 3시에 점검


<blockquote>
<p>[중요] 경로(&lt;path&gt;)나 규칙(&lt;rule&gt;)에 공백(띄어쓰기)이 있다면 반드시 따옴표(” “)로 감싸야 합니다.</p>
</blockquote>
<hr>
<h1>8. 상태바 읽는 법</h1>
<p>상태바는 화면 맨 아래에 표시되며, 현재 프로그램의 상태를 보여줍니다.</p>
<p><code>[Status] Focus:F1 | Selected: downloads/setup.bin | Watch: ON | Snapshots: 23 | 14:03:12</code></p>
<ul>
<li><strong>Focus</strong>: 현재 키 입력이 활성화된 창 (F1: 디렉토리, F2: 채팅, F3: 명령어)</li>
<li><strong>Selected</strong>: 현재 커서가 위치한 항목 (파일 또는 폴더명)</li>
<li><strong>Watch</strong>: 에이전트가 파일 시스템을 실시간 감시 중인지 (ON/OFF)</li>
<li><strong>Snapshots</strong>: 저장된 스냅샷의 총 개수</li>
</ul>
<hr>
<h1>9. 데이터 안전 수칙</h1>
<ol>
<li>항상 <strong>예상 결과 미리보기(드라이런)</strong> → <strong>승인</strong> → <strong>적용(커밋)</strong> 순서를 지켜주세요.</li>
<li>중요한 작업 전후로 **스냅샷(복구 지점)**을 만들어 안전장치를 마련하세요.</li>
<li>정책은 파일을 바로 삭제하기보다 <strong>격리(Quarantine)를 우선</strong>합니다. <code>.ufms/quarantine/</code> 폴더를 주기적으로 검토한 후 수동으로 최종 삭제하는 것을 권장합니다.</li>
</ol>
<hr>
<h1>10. 문제 해결 (트러블슈팅)</h1>
<ul>
<li><strong>화면이 깨져 보일 때</strong>
<ul>
<li>터미널 프로그램의 글꼴을 **고정폭 글꼴(모노스페이스 폰트)**로 설정해야 합니다. (예: D2Coding, Consolas 등)</li>
<li>필요시 <strong>ASCII 외곽선 모드</strong>로 변경해 보세요.</li>
</ul>
</li>
<li><strong>색이 과하게 튈 때</strong>
<ul>
<li><strong>16색 기본(폴백) 모드</strong>를 사용해 보세요.</li>
</ul>
</li>
<li><strong>상태바에 ‘Watch: OFF’ 라고 뜰 때</strong>
<ul>
<li><strong>에이전트가 동작하지 않는 것</strong>입니다. <code>./build/ufms_agent</code> 명령어로 에이전트를 다시 실행해 주세요. (1번 섹션 참고)</li>
</ul>
</li>
<li><strong>권한 오류가 날 때</strong>
<ul>
<li>접근 권한이 없는 폴더에 접근하려 할 때 발생합니다. 폴더 권한을 조정하거나, 에이전트를 관리자 권한으로 실행해야 할 수 있습니다.</li>
</ul>
</li>
</ul>
<!-- notionvc: accbe64c-e329-4b2b-8a08-98e1705ed337 --># 0. 이 프로그램은 무엇인가요?

UFMS는 **터미널(명령어 기반 화면)에서 작동하는 파일 스토리지 관리 프로그램**입니다.

가장 큰 특징은 팀원들과 **채팅으로 논의하고 승인**하며, 정해진 **정책(규칙)에 따라 파일을 안전하게 정리**하는 것입니다. 모든 작업은 다음과 같은 안전한 절차를 따릅니다.

1. 정리 전에 **예상 결과(드라이런)를 미리 확인**합니다.
2. 채팅창에서 **여러 명(예: N명 중 2명)의 승인**을 받아야만 합니다.
3. 승인이 완료되면 파일 정리가 **안전하게 적용(커밋)**됩니다.
4. 모든 작업은 **스냅샷(복구 시점)으로 기록**되어 언제든 이전 상태로 돌아갈 수 있습니다.

[[이 서비스가 왜 혁신적인가?](https://www.notion.so/2a9b9a814b5b80e8a4b5ca1a9fabde4b?pvs=21)](https://www.notion.so/2a9b9a814b5b80e8a4b5ca1a9fabde4b?pvs=21)

---

# 1. 설치와 실행 — 처음 사용자를 위해

### # 테스트 환경 준비

```bash
bash scripts/dev/reset_repo.sh
```

### # 프로그램 빌드 (설치)

```bash
make shared && make server && make agent && make client
```

### # 프로그램 실행 (터미널 3개 필요)

UFMS를 사용하려면 3개의 터미널 창이 각각 필요합니다.

1. **(터미널 1)** **서버 실행**`bash ./build/ufms_server`
2. **(터미널 2)** **에이전트(작업 수행 도구) 실행**`bash ./build/ufms_agent`
3. **(터미널 3)** **사용자 화면(TUI) 실행**`bash ./build/ufms_client`

사용자 화면(TUI)은 크게 3 영역으로 나뉩니다:

- **F1:** 디렉토리 트리 (폴더 구조)
- **F2:** 채팅 및 작업 기록
- **F3:** 명령어 입력창

---

# 2. 화면 구조와 이동 — cd가 기본

폴더(디렉토리) 이동은 **`cd` 명령어**를 기본으로 사용합니다.

- `cd ~/downloads` — ‘downloads’ 폴더로 이동합니다.
- `cd ..` — 상위 폴더로 이동합니다.
- `cd -` — 바로 직전에 있었던 폴더로 이동합니다.
- `cd ~` — 홈 폴더로 이동합니다.
- `cd ./2024` — 현재 폴더 내의 ‘2024’ 폴더로 이동합니다.

이동하면 화면 하단 **상태바의 ‘CWD’ (현재 작업 경로)**가 바뀌며, 이 경로가 다음 명령어의 기준이 됩니다.

### 보조 키

- **↑ / ↓** : 위아래 행 이동
- **Enter** 또는 **→** : 하위 폴더 진입
- **←** : 상위 폴더로 이동
- (고급) Vim 편집기 방식의 키(h/j/k/l, gg, G)도 지원합니다.

---

# 3. 입력창 한 줄로 채팅과 명령을 모두 처리

모든 입력은 화면 맨 아래 **한 줄짜리 입력창(F3)**에서 처리합니다. 헷갈리지 않도록 정해진 규칙에 따라 채팅과 명령어를 구분합니다.

### 3.1 구분 규칙 — 쉽게 기억하는 3가지

1. **`/` (슬래시)로 시작**하면 → **명령어**로 인식합니다.
2. `cd`, `help`처럼 **미리 정해진 키워드**로 시작하면 → **명령어**로 인식합니다.
3. **그 외 모든 입력**은 → **채팅** 메시지로 전송됩니다.

입력창 앞의 **안내 표시(프롬프트)**를 보면 현재 어떤 모드인지 바로 알 수 있습니다.

- `[Cmd] > ...` : 명령어 모드
- `[Chat @ #job-77] > ...` : 채팅 모드
- `[ASK: job-77] > ...` : 시스템의 질문(ASK)에 답변 대기 중

### 3.2 예시

- `cd ~/downloads` → **명령어**: ‘downloads’ 폴더로 이동
- `/policy simulate "atime>90d under ."` → **명령어**: 예상 결과 미리보기(드라이런) 실행
- `오늘 3시에 커밋할까?` → **채팅**: 현재 채널로 메시지 전송
- `#ops 내일 시연 준비 ㄱ` → **채팅**: `#ops` 채널로 메시지 강제 전송
- `@민수 /approve` → **채팅**: `@민수`를 언급하며 `/approve`라는 텍스트를 전송 (명령어 아님)
- `/approve` → **명령어**: 현재 활성화된 작업(job)에 대해 승인

### 3.3 ASK 빠른 응답

오른쪽 채팅/작업 기록(F2) 창에 **[ASK] 1) 예 2) 아니오** 와 같은 선택지가 나타날 때가 있습니다.

- 이때는 입력창에 **숫자( `1` 또는 `2` 등)만 입력하고 Enter**를 누르면 바로 응답이 전송됩니다.
- `/choose 2` 처럼 명령어로 입력하는 것도 가능합니다.
- (주의) 시스템의 질문(ASK)이 활성화되어 있지 않을 때 숫자를 입력하면 일반 채팅으로 전송됩니다. 입력창 앞의 **[ASK: job-XX] 표시**를 꼭 확인하세요.

### 3.4 입력 모드 고정하기 (토글)

- **F3** : 입력창으로 포커스(활성화) 이동
- **Alt + /** : **명령 모드 고정** (안내 표시가 항상 `[Cmd]`가 됨)
- **Alt + c** : **채팅 모드 고정** (안내 표시가 항상 `[Chat @ ...]`가 됨)
- (안전장치) 모드가 고정된 상태에서도, **’3.1 구분 규칙’은 동일하게 적용**됩니다. (예: 명령 모드가 고정된 상태여도 `/` 없이 입력하면 채팅으로 나감) 따라서 실수로 잘못 입력하는 것을 방지해 줍니다.

### 3.5 편집 및 입력 기록

- **↑ / ↓** : **이전 입력 기록 보기** (명령어/채팅 모두 포함)
- **Ctrl + Enter** : **여러 줄 채팅 입력**
- **Esc** : **현재 입력 내용 지우기**
- **Tab / Shift + Tab** : **상단 탭(F1, F2, F3 영역) 간 이동**

### 3.6 실수 방지 안전장치

- `cd`와 같은 **내장 명령어 키워드는 절대 채팅으로 전송되지 않습니다.**
- `/approve` (승인) 같은 중요 명령은 **‘job-77에 승인할까요? (y/N)’** 처럼 짧은 확인 질문이 나타날 수 있습니다.
- 가장 좋은 예방책은 **입력창 앞의 안내 표시([Cmd] 또는 [Chat])를 확인**하는 습관입니다. 이것만 봐도 90%의 실수를 막을 수 있습니다.

---

# 4. 채널·자동 전환·핀(고정)

### 4.1 채널 종류

- `#ops` : **기본 운영 채널**
- `#job-77` : **특정 작업 채널** (작업 진행, 시스템 질문[ASK], 결과가 표시됨)
- `#path:/...` : **경로별 대화 채널** (특정 파일이나 폴더에 대한 대화)

### 4.2 자동 전환과 생성

- **자동 따라가기(Auto-Follow) 켜짐~~(ON) 상태~~**에서 `cd` 명령어로 폴더를 바꾸면, 해당 폴더에 대한 채널이 있을 경우 **채팅창(F2)도 그 채널로 자동 전환**됩니다.
- 만약 채널이 없다면, 현재 채팅 채널을 유지한 채 화면 상단에 **‘스레드 없음 —** `n`**으로 생성’** 같은 **알림 메시지**가 잠시 뜹니다.
- **p 키** : **핀(채널 고정) 기능**을 켜고 끌 수 있습니다. 핀으로 고정된 상태에서는 `cd`로 폴더를 옮겨도 오른쪽 채팅창은 바뀌지 않습니다.

### 4.3 메시지 전송 위치 (라우팅)

- 시스템이 보내는 알림(질문, 완료, 오류 등)은 관련된 **‘작업 채널’**과 **‘경로 채널’**에 **동시에 게시**됩니다.
- 사용자가 채팅 입력 시 **`#채널명 안녕하세요`** 처럼 입력하면, 현재 보고 있는 채널과 상관없이 **해당 채널로 메시지를 보낼 수 있습니다.**

---

# 5. 핵심 작업 흐름 (워크플로우)

### 5.1 스캔과 예상 결과 미리보기 (드라이런)

1. 원하는 폴더로 이동합니다.
> `cd ~/downloads`
2. 정책(규칙)을 적용했을 때의 예상 결과를 미리 봅니다 (드라이런).
> `/policy simulate "atime>90d under ."`
> *(예: “90일 이상 접근 안 한 파일(atime>90d)을 현재(.) 폴더 밑에서 찾아라”)*
- 오른쪽 **작업 채널(#job-XX)**에 진행률과 **변경될 내역(diff) 요약**이 실시간으로 표시됩니다.

### 5.2 승인과 적용 (커밋)

1. 예상 결과를 확인 후, 내가 먼저 승인합니다.
> `/approve`
2. (팀원) 다른 팀원도 승인하여 (예: 총 2표) 조건이 충족되면, 파일 정리가 **자동으로 시작(커밋)**됩니다.
> `/approve`
- 진행률 막대가 표시되고, 작업이 끝나면 **[OK] 완료: 절감 8.2GB** 와 같은 결과 메시지가 나타납니다.

### 5.3 스냅샷과 복원

- **복구 시점(스냅샷) 만들기** (메모: ‘정리 작업 완료 후’)
> `/snapshot create --note "post-cleanup"`
- **스냅샷 목록 보기**
> `/snapshot list`
- **특정 스냅샷으로 복원하기** (예: 23번)
> `/snapshot restore 23`
> *(기본적으로 변경된 부분만 복원합니다.)*

---

# 6. 정책(규칙) 동작 요약

- **오래된 파일 (예: atime>90d)**
    - 미리보기(드라이런) 목록 확인 후, 적용(커밋) 시 **`.ufms/quarantine/` (격리 폴더)**로 이동됩니다. (바로 삭제되지 않습니다.)
- **중복 파일 (duplicate)**
    - 동일한 파일(고유값 기준) 중 1개만 남기고, 나머지는 **연결(링크)로 만들거나 제거**합니다.
- **깨진 링크 (broken symlink)**
    - 시스템이 **[ASK] 1) 삭제할까요? 2) 다른 대상으로 다시 연결할까요?** 라고 질문합니다. 숫자로 답변하면 됩니다.
- **충돌 (conflict)**
    - 파일 충돌 시 **[ASK] 1) 기존 것 유지 2) 새것으로 덮어쓰기 3) 둘 다 보관** 중 선택할 수 있습니다.

---

# 7. 주요 명령어 요약 (치트시트)

| 명령어 | 설명 | 예시 |
| --- | --- | --- |
| `cd <path>` | 디렉토리(폴더)를 이동합니다. | `cd ~/downloads`, `cd ..`, `cd -` |
| `/policy simulate "<rule> under <path>"` | 정책(규칙)의 예상 결과를 미리 봅니다. | `/policy simulate "atime>90d under ."` |
| `/approve` | 현재 활성화된 작업(Job)을 승인합니다. | `/approve` |
| `/snapshot create --note "..."` | 현재 상태를 스냅샷(복구 시점)으로 만듭니다. | `/snapshot create --note "post-cleanup"` |
| `/snapshot list` | 스냅샷 목록을 봅니다. | `/snapshot list` |
| `/snapshot restore <id>` | 특정 ID의 스냅샷으로 복원합니다. | `/snapshot restore 23` |
| `#채널명 메시지` | 해당 채널로 바로 채팅을 전송합니다. | `#ops 오늘 3시에 점검` |

> [중요] 경로(<path>)나 규칙(<rule>)에 공백(띄어쓰기)이 있다면 반드시 따옴표(” “)로 감싸야 합니다.
> 

---

# 8. 상태바 읽는 법

상태바는 화면 맨 아래에 표시되며, 현재 프로그램의 상태를 보여줍니다.

`[Status] Focus:F1 | Selected: downloads/setup.bin | Watch: ON | Snapshots: 23 | 14:03:12`

- **Focus**: 현재 키 입력이 활성화된 창 (F1: 디렉토리, F2: 채팅, F3: 명령어)
- **Selected**: 현재 커서가 위치한 항목 (파일 또는 폴더명)
- **Watch**: 에이전트가 파일 시스템을 실시간 감시 중인지 (ON/OFF)
- **Snapshots**: 저장된 스냅샷의 총 개수

---

# 9. 데이터 안전 수칙

1. 항상 **예상 결과 미리보기(드라이런)** → **승인** → **적용(커밋)** 순서를 지켜주세요.
2. 중요한 작업 전후로 **스냅샷(복구 지점)**을 만들어 안전장치를 마련하세요.
3. 정책은 파일을 바로 삭제하기보다 **격리(Quarantine)를 우선**합니다. `.ufms/quarantine/` 폴더를 주기적으로 검토한 후 수동으로 최종 삭제하는 것을 권장합니다.

---

# 10. 문제 해결 (트러블슈팅)

- **화면이 깨져 보일 때**
    - 터미널 프로그램의 글꼴을 **고정폭 글꼴(모노스페이스 폰트)**로 설정해야 합니다. (예: D2Coding, Consolas 등)
    - 필요시 **ASCII 외곽선 모드**로 변경해 보세요.
- **색이 과하게 튈 때**
    - **16색 기본(폴백) 모드**를 사용해 보세요.
- **상태바에 ‘Watch: OFF’ 라고 뜰 때**
    - **에이전트가 동작하지 않는 것**입니다. `./build/ufms_agent` 명령어로 에이전트를 다시 실행해 주세요. (1번 섹션 참고)
- **권한 오류가 날 때**
    - 접근 권한이 없는 폴더에 접근하려 할 때 발생합니다. 폴더 권한을 조정하거나, 에이전트를 관리자 권한으로 실행해야 할 수 있습니다.