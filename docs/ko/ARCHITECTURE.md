# OnlyOne — 시스템 아키텍처

[English](../ARCHITECTURE.md) · [한국어 README](../../README.ko.md)

## 1. 역할

OnlyOne은 OAuth 2.0 Authorization Server이자 OIDC OpenID Provider(OP)다. OAuth는 접근 권한 위임 규약이고, 로그인 신원 확인은 OIDC의 ID Token을 사용한다. 각 연결 서비스(Relying Party, RP)가 자기 앱의 세션·데이터·권한·제재 결정을 관리한다.

```mermaid
flowchart LR
 U[사용자] --> L[OnlyOne 로그인·동의 UI]
 L --> OP[OAuth / OIDC Provider]
 OP --> I[Identity & Credential Store]
 OP --> K[Signing Key Store]
 A[서비스 A] -->|ISA Auth / OIDC| OP
 B[서비스 B] -->|ISA Auth / OIDC| OP
 C[서비스 C] -->|표준 OIDC| OP
 A --> AP[A 독립 계정·권한]
 B --> BP[B 독립 계정·권한]
 C --> CP[C 독립 계정·권한]
```

A의 내부 ban은 AP에만 저장되고 OP, BP, CP에 전파되는 인터페이스 자체가 없다.

## 2. 권장 스택

- TypeScript/Node.js + 검증된 OIDC 서버 구현체(예: oidc-provider; 실제 버전·지원 정책·적합성은 구현 시 검증). OAuth/JWT/암호를 직접 구현하지 않는다.
- React/TypeScript + Asharyu Design System: 로그인, 복구, 서비스 동의, 보안 및 개발자 관리 UI.
- PostgreSQL: 영속 ID, 수단과 연결, 동의, 단기 인증 상태의 원자적 처리. 초기에는 단일 DB와 트랜잭션으로 단순화; Redis는 부하 필요성이 검증될 때 도입.
- 표준 WebAuthn 서버 라이브러리, TLS, KMS/비밀 저장소. 운영 서명키는 코드·컨테이너·일반 DB와 분리.
- OCI/Docker, 마이그레이션, 환경 설정으로 배포 대상 독립. 처음부터 별도의 마이크로서비스 군을 만들지 않고 모듈러 모놀리스를 권장.
- 도메인 예시는 `https://auth.example.com` (미결정). 발급자 issuer와 WebAuthn RP ID는 운영 전 확정한다.

## 3. 데이터 설계

| 엔티티 | 핵심 필드·규칙 |
| --- | --- |
| identities | id (암호학적 무작위 UUID), created_at, deletion_requested_at. 외부 ID·이메일과 독립 |
| credentials | credential_id, identity_id, type, public_key, metadata, last_used_at, revoked_at. 다중 허용 |
| recovery_credentials | identity_id, secret_hash, used_at. 평문 비밀 미보관, 1회용 |
| federated_links | identity_id, provider_issuer, provider_sub, verified_at. (issuer, sub) 유일 |
| clients | client_id, owner, redirect_uris, type, token_auth_method, enabled |
| subjects | identity_id, sector/client_id, opaque_sub. 동일 연결에는 불변, 서비스 간 상관 최소화 |
| grants | identity_id, client_id, allowed_scopes, granted_at, revoked_at |
| auth_sessions | session_id_hash, identity_id, expires_at, security_state |
| authorization_codes | code_hash, client_id, redirect_uri, PKCE challenge, expiry, consumed_at |
| refresh_families | family_id, client_id, grant_id, token_hash, rotation/reuse state |
| audit_events | event_type, target_id, timestamp, actor, 최소 보안 정보. 별도 보관 기간 |

전역 사용자 ban, app의 서비스 평판, 앱 내부 권한/구독 상태 테이블은 만들지 않는다. RP는 `(iss, sub)`를 안정적 계정 매핑 키로 사용하고 이메일로 자동 병합하지 않는다. 다중 클라이언트의 공통 subject는 같은 인증된 sector에 실제로 필요한 경우만 허용.

## 4. 프로토콜 표면

- GET `/.well-known/openid-configuration`: issuer, endpoints, 지원 grant·scope·alg 등.
- GET `/jwks.json`: 서명 검증 공개키.
- GET/POST `/authorize`: 사용자 로그인·동의 및 authorization code 발급.
- POST `/token`: authorization_code 및 refresh_token 처리.
- POST `/revoke`: 해당 토큰·grant의 폐기.
- GET `/userinfo`: 요청·동의된 최소 claims.
- 선택: 표준 end-session 및 introspection은 필요성에 따라 확장.
- 자체 계정 관리: 패스키·복구 코드, 연결 서비스, 활성 세션, 연결 해제, 삭제.
- 개발자 등록: redirect URI와 client type 검증. MVP에서는 승인된 테스트 클라이언트 수동 등록; 공개 동적 등록은 후속 검토.

표준 scopes: openid 기본, profile/email는 개별 선택. offline_access는 필요한 장기 세션에 별도 동의. ID Token은 RP의 인증 판단용; Access Token은 명시된 audience의 API 호출용으로 용도를 혼동하지 않는다.

## 5. 인증 플로우

1. RP가 `client_id`, 정확히 등록한 `redirect_uri`, `state`, `nonce`, PKCE S256 challenge를 생성하고 `/authorize`에 전달.
2. OnlyOne이 자체 패스키로 검증하거나 가입된 별도 인증 수단을 사용하고 요청 도메인·공개 정보 범위를 표시.
3. 인증 후 사용자 동의 범위 내에서 1회용 code 반환.
4. RP(웹 BFF 권장)가 code와 verifier로 token 교환. 서명, issuer, audience, nonce, 만료 및 필요 시 azp 검증 후 앱 세션 발급.
5. 앱 A의 로그아웃/이용 제한은 앱 A에서 처리. OnlyOne 연결 해제는 A의 grant/refresh token만 폐기. B와 C의 grant는 보존.
6. 전체 기기 로그아웃·계정 삭제는 사용자가 명시적으로 실행한 전역 동작. 이미 발급된 오프라인 JWT는 만료까지 제한이 있을 수 있음.

모바일은 시스템 브라우저 + PKCE, 검증된 HTTPS App/Universal Link 또는 규격에 맞는 native redirect. 내장 WebView로 외부 인증 정보를 수집하지 않는다.

## 6. 개발 구조 (예정)

```text
onlyone/
  README.md
  LICENSE
  docs/                 # 철학·보안·개발 규격
  apps/
    issuer/             # OIDC 서버 + 계정 API
    account-web/        # 가입·동의·복구·연결 관리
    demo-relying-app/   # 서로 분리된 A/B 클라이언트
  packages/
    domain/             # 독립 ID·grant·복구 도메인
    config/             # 검증된 환경 구성
    testing/            # 표준 적합성·연쇄 차단 회귀
  infra/                # 컨테이너·DB·마이그레이션·백업
```

이 구조는 구상이며 현재 빈 앱 폴더·미구현 코드를 생성하지 않는다. ISA Auth SDK는 기존 별도 저장소에서 관리한다.

## 7. 표준 근거

- [OpenID Connect Core 1.0](https://openid.net/specs/openid-connect-core-1_0.html)
- [OAuth 2.0 Security BCP — RFC 9700](https://www.rfc-editor.org/rfc/rfc9700)
- [OAuth 2.0 for Native Apps — RFC 8252](https://www.rfc-editor.org/rfc/rfc8252)
- [WebAuthn Level 2 — W3C Recommendation](https://www.w3.org/TR/webauthn-2/)
