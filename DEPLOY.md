# donggring.com 배포 안내 — GitHub Pages + 가비아 DNS (3분)

이 폴더(`donggring-site/`)는 **호스팅비 0원**으로 `https://donggring.com`이 되도록 만든 정적 사이트입니다.
GitHub Pages(무료, HTTPS 자동)에 올리고 가비아 DNS만 연결하면 끝나요. 한 번만 해 두면 다시 건드릴 일이 없습니다.

| 주소 | 파일 |
| --- | --- |
| `https://donggring.com` | `index.html` |
| `https://donggring.com/privacy` | `privacy/index.html` |
| `https://donggring.com/terms` | `terms/index.html` |
| `https://donggring.com/support` | `support/index.html` |

> 이미 `CNAME` 파일(`donggring.com`)이 들어 있어서, GitHub 저장소에 올리면 GitHub Pages가 도메인을 자동으로 인식합니다.
> DNS 설정 순서만 지키면 됩니다: **① 저장소 만들기 → ② 파일 올리기 → ③ 가비아 DNS → ④ GitHub Pages 켜기**.

---

## 0. 준비물 (30초)

- [ ] GitHub 계정 `woosang2026` 로그인
- [ ] 가비아(My가비아) 로그인 — `donggring.com` 도메인이 보이는 계정
- [ ] 이 폴더(`donggring-site/`) 전체: `index.html`, `styles.css`, `CNAME`, `404.html`, `robots.txt`, `sitemap.xml`, `DEPLOY.md`, `assets/`, `privacy/`, `terms/`, `support/`

> 💡 **락교에게 맡기기**: "donggring-site GitHub에 올려줘"라고 말하면 저장소 생성·푸시·Pages 설정까지 대신 해 드립니다. 그다음 **③ 가비아 DNS**와 **④ Custom domain 입력·Enforce HTTPS 체크**만 직접 해 주시면 돼요(둘 다 로그인이 필요한 단계).

---

## ① GitHub 저장소 만들기 (1분)

1. 브라우저에서 **https://github.com/new** 를 엽니다.
2. 아래처럼 채웁니다.

| 칸 | 넣을 값 |
| --- | --- |
| Repository name | `donggring-site` |
| Description | (비워도 됨) `동그링 공식 웹사이트` |
| Public / Private | **Public** (무료 GitHub Pages는 Public에서 바로 됩니다) |
| Add a README file | **체크하지 않음** |
| Add .gitignore / license | **None / None** |

3. **Create repository** 를 누릅니다.

---

## ② 파일 올리기 (1분)

### 방법 A — 웹 화면에서 끌어다 놓기 (가장 쉬움)

1. 새 저장소 화면에서 **Add file → Upload files** 를 누릅니다.
2. `donggring-site` 폴더 **안의 내용물 전체**(폴더 5개 + 파일들)를 끌어다 놓습니다.
   - ⚠️ 폴더를 `donggring-site`째 올리지 말고, **그 안의 `index.html`이 저장소 맨 위에 오게** 해 주세요.
   - ⚠️ `assets/`, `privacy/`, `terms/`, `support/` 폴더 구조는 그대로 유지되어야 합니다.
3. 맨 아래 **Commit changes** 를 누릅니다. (파일이 30개 안팎이라 한 번에 올라갑니다)

### 방법 B — 락교가 대신 올리기

"donggring-site GitHub에 올려줘"라고 말해 주세요. `git`/`gh`가 이미 로그인되어 있어 저장소 생성·푸시까지 자동으로 됩니다.

### (선택) 미리보기

파일이 올라가면 **Settings → Pages → Build and deployment** 에서 Source를 **Deploy from a branch** / Branch **main** / **/(root)** 로 고르고 Save.

1~2분 뒤 `https://woosang2026.github.io/donggring-site/` 에서 도메인 연결 전에도 미리 볼 수 있어요. (상대경로로 만들었기 때문에 하위 주소에서도 그대로 열립니다)

---

## ③ 가비아 DNS 설정 (1분) — 가장 중요한 단계

1. **My가비아** → **서비스 관리 → 도메인** → `donggring.com` 옆 **[관리]** → **DNS 정보 → DNS 설정** → **[레코드 수정]**.
2. **[레코드 추가]** 를 눌러 아래 **다섯 개**를 넣습니다. (기존에 `@`나 `www`에 다른 A/CNAME 레코드가 있으면 **삭제**)

| 타입 | 호스트 | 값 (위치) | TTL |
| --- | --- | --- | --- |
| A | `@` | `185.199.108.153` | 600 (또는 기본) |
| A | `@` | `185.199.109.153` | 600 |
| A | `@` | `185.199.110.153` | 600 |
| A | `@` | `185.199.111.153` | 600 |
| CNAME | `www` | `woosang2026.github.io.` | 600 |

3. 각 줄의 **[확인]** → 맨 아래 **[저장]** 까지 꼭 누릅니다. (저장 안 하면 아무 일도 안 일어나요)

> ⚠️ **가비아 CNAME 값 끝의 점(.)** — `woosang2026.github.io.` 처럼 **마지막에 점을 꼭 붙이세요.** 점이 없으면 가비아가 뒤에 `donggring.com`을 붙여 엉뚱한 주소가 됩니다. 점이 붙은 값이 형식 오류로 거절되면 점 없이 넣어도 되지만, 그때는 화면의 미리보기 값이 `woosang2026.github.io.donggring.com`이 아닌지 꼭 확인하세요.
>
> 📪 **메일은 건드리지 마세요** — `help@donggring.com` 포워딩용 **MX·TXT 레코드는 그대로 두세요.** 위 A·CNAME 만 추가하면 됩니다.
>
> 🔒 (선택·보안) GitHub **계정 Settings → Pages → Add a domain** 에 `donggring.com`을 넣으면 `_github-pages-challenge-woosang2026` TXT 레코드를 안내합니다. 그 값을 가비아에 TXT로 추가하고 Verify를 누르면, 나중에 저장소를 지우더라도 남이 이 도메인을 가로채지 못하게 막아 줍니다.

---

## ④ GitHub Pages 켜기 + HTTPS (1분)

1. 저장소 `donggring-site` → **Settings → Pages**.
2. **Build and deployment**: Source **Deploy from a branch**, Branch **main**, 폴더 **/(root)** → **Save**.
3. 잠시 기다린 뒤 **Custom domain** 칸에 `donggring.com` 이 이미 채워져 있는지 확인합니다. (비어 있으면 입력 후 **Save**) — `CNAME` 파일이 있어서 보통 자동으로 채워집니다.
4. DNS가 반영되면 초록색 **DNS check successful** 이 뜹니다. (보통 몇 분~1시간, 길면 24시간)
5. **Enforce HTTPS** 체크 박스가 활성화되면 **꼭 체크**합니다. (인증서 발급 전에는 회색으로 비활성)
   - 인증서가 계속 안 붙으면: Custom domain을 지우고 Save → 1분 뒤 같은 값 다시 입력 → Save → 다시 체크.

---

## ⑤ 확인 (30초)

주소창에 차례로 열어 봅니다. **https://** 로 열리고 자물쇠가 보이면 성공이에요.

- [ ] `https://donggring.com` — 랜딩 페이지(로고·가격·약속)
- [ ] `https://donggring.com/privacy` — 개인정보 처리방침
- [ ] `https://donggring.com/terms` — 이용약관
- [ ] `https://donggring.com/support` — 지원 · FAQ
- [ ] `https://www.donggring.com` — `donggring.com`으로 자동 이동
- [ ] `http://donggring.com` — `https://`로 자동 이동

터미널이 편하면:

```bash
nslookup donggring.com 8.8.8.8        # 185.199.108~111.153 네 개가 나오면 정상
nslookup www.donggring.com 8.8.8.8    # woosang2026.github.io 별칭이 보이면 정상
```

---

## 자주 막히는 곳 (체크리스트)

| 증상 | 확인할 것 |
| --- | --- |
| 404 / 흰 화면 | `index.html` 이 저장소 **맨 위(root)** 에 있는지. `assets/`, `privacy/` 폴더가 함께 올라갔는지. Settings → Pages의 Branch가 `main` / `/(root)` 인지 |
| `DNS check unsuccessful` | 가비아 DNS에서 **저장**까지 눌렀는지, A 레코드 4개가 모두 들어갔는지, 예전 레코드가 남아 있지 않은지. 반영까지 최대 24시간 |
| `www`만 안 열림 | CNAME 호스트가 `www`(또는 `www.donggring.com`), 값이 `woosang2026.github.io.` 인지 |
| `https`가 안 됨 | Enforce HTTPS 체크 전에 인증서 발급 대기(수 분~수 시간). Custom domain 지웠다 다시 입력해 보기 |
| 사이트가 흰 화면인데 소스는 있음 | `styles.css` 가 저장소 맨 위에 있는지 (폴더 안에 들어갔으면 안 됨) |
| DNS를 바꿨는데 응답 실패 | `nslookup -type=NS donggring.com` 으로 네임서버가 가비아(`ns.gabia.co.kr` 등)인지 확인 |
| 도메인 설정 후에도 예전 화면 | 브라우저 캐시·DNS 캐시. 시크릿 창이나 휴대폰 LTE로 다시 열어 보기 |

---

## 📌 출시 전에 꼭 할 일 (사이트와 별개)

이 사이트의 **개인정보 처리방침·이용약관·지원 페이지는 초안(v0.3)** 이고, 확정되지 않은 항목은 지어내지 않고 `출시 전 확정` 표시로 두었습니다. **App Store 심사 제출 전에** 아래를 실제 값으로 바꿔 주세요 (값이 정해지면 락교가 일괄 반영합니다).

- [ ] `[영문 성명]` → Apple 계정과 같은 영문 법적 성명 (예: `Woosang Ahn`)
- [ ] `[사업자등록번호]` · `[사업장 주소]` · `[전화번호]` → 사업자등록 후 (Apple은 지원 URL에 **실제 연락처: 상호/성명, 이메일, 전화번호, 주소**가 보이기를 요구합니다)
- [ ] `[YYYY년 M월 D일]` → 시행일
- [ ] `[AI API 업체명]` · `[국가]` · `[보관 기간]` · `[클라우드/서버 제공자]` · `[AI TTS 제공자]` → 실제 채택 업체 확정 후
- [ ] 변호사/개인정보보호 전문가 최종 검토 (특히 국외 이전·아동 동의)

> 문서를 고칠 때 원본은 `donggring-launch/01-privacy-policy-draft.md` · `02-terms-of-service-draft.md` 이고, `donggring-site/` 의 HTML이 게시본입니다. 두 곳을 함께 맞춰 주세요.
