# OnlyOne — 프로토타입 구상

[English](../PROTOTYPE.md) · [한국어 README](../../README.ko.md)

## 1. 첫 번째 데모의 목적

서비스의 철학을 한 번의 실험으로 증명한다. “앱 A가 사용자를 차단해도 OnlyOne 신원 및 앱 B의 인증에는 영향이 없다.”

### 사용자 화면

- 첫 화면: “하나의 정체성, 무수한 연결.” 기능 설명보다 작은 로그인 선택, 패스키로 시작, 자세히 보기.
- 가입: 계정 이름(실명 불필요), 패스키 생성, 오프라인 복구 코드 확인 및 두 번째 수단 등록 권장.
- 인증 동의: 요청 앱의 이름/검증 도메인, 공개 범위 표시, 허용·거부. 기본 openid, 추가 선택 profile/email.
- 개인 콘솔: ID(사용자용 식별 핸들), 연결 A/B 각각의 동의 범위와 해제 버튼, 인증 수단 관리, 활성 세션, 복구 안내. raw 내부 UUID나 글로벌 추적 ID는 앱에 노출하지 않는다.
- 개발자 콘솔: 테스트 OAuth client 등록, issuer/discovery/redirect 안내, SDK 예제 복사.
- 스타일: Asharyu 기반 한지/나전의 조용한 대비, 큰 여백과 명료한 상태 표시. 신뢰감이 우선이며 과도한 마케팅, 무한 스크롤·광고는 배제. 한국어/영어 우선, 접근성·키보드 동작·모바일 대응.

## 2. 실연 시나리오

| 순서 | 조작 | 기대 결과 |
| --- | --- | --- |
| 1 | OnlyOne 신규 가입, 복구 코드 보관 | 독립 identity와 passkey 생성 |
| 2 | 예제 A, B에서 동일 계정 로그인 | 서로 다른 pairwise sub, 각각의 app 사용자 매핑 |
| 3 | A의 테스트 관리자에서 로컬 이용 정지 | A만 접근 거부 |
| 4 | B 새 로그인, OnlyOne 콘솔 열기 | 성공, B의 저장 데이터 및 기존 매핑 유지 |
| 5 | A OAuth 연결 해제 | A grant 폐기, B 로그인/refresh는 성공 |
| 6 | 한 인증 수단 제거하고 다른 수단이나 복구 코드 사용 | 원래 OnlyOne ID와 B 매핑 보존 |
| 7 | 서버를 테스트용 백업에서 복구 | 동일 issuer 및 subject/grant 데이터 확인 |

A/B 예제의 차단은 명시적으로 해당 로컬 예제 서버에만 존재. 실제 서비스의 이용 제한 회피를 시연하지 않는다.

## 3. 기술 MVP

- 로컬 Docker Compose: PostgreSQL, issuer(고정 dev HTTPS 호스트 권장), 계정 UI, 예제 RP A/B. 실제 WebAuthn이 동작 가능한 신뢰할 수 있는 로컬 origin을 사용한다.
- 공개 테스트용 로그인은 실사용자 정보가 아닌 테스트 데이터 사용.
- OIDC discovery/JWKS, PKCE code flow, userinfo, revocation, refresh rotation, 사용자 연결/해제, 패스키 및 복구.
- 별도 수동 등록된 client 2개와 전용 redirect URI, 서로 독립된 RP storage, pairwise subject.
- 최초 ISA Auth 통합은 기존 패키지 버전과의 호환 규격 확정 후 한 테스트 클라이언트에서 수행. 두 번째 RP는 표준 OIDC 라이브러리를 사용하여 SDK 종속이 없음을 증명.

## 4. 완료 판정

- [ ] 새 사용자 가입 → A/B 실제 OIDC 로그인.
- [ ] A 차단·grant 폐기·refresh reuse 처리에도 B 및 OnlyOne 독립 로그인 유지.
- [ ] 외부 계정 없이 사용 가능, 인증 수단 교체 후 동일 계정 유지, 복구 코드 재사용 거부.
- [ ] 잘못된 redirect, PKCE, nonce, issuer, audience, 서명, 만료, CSRF 거부.
- [ ] 서비스별 subject 분리, 최소 scopes, 동의 철회 확인.
- [ ] 토큰·복구 코드·개인정보의 로그 노출 검사, 재시도·동시 code 소비의 원자성.
- [ ] 실제 브라우저 및 모바일 호환성, 키보드/스크린리더 동작, DB+키 백업 복원 리허설.
- [ ] ISA Auth 기존 공급자 회귀 통과 및 별도 표준 OIDC 클라이언트 상호운용.
- [ ] 공개 전 OIDC 적합성 테스트, 의존성·위협 검토, 개인정보/운영 정책 검토.

현재 모든 항목은 구현 전 계획이다. 합격 기준을 충족하기 전에는 운영 서비스를 제공하거나 실사용 토큰을 발급하지 않는다.
