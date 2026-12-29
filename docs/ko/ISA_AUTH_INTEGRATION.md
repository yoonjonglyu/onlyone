# ISA Auth × OnlyOne — 연결과 전파

[English](../ISA_AUTH_INTEGRATION.md) · [한국어 README](../../README.ko.md)

## 1. 관계

[ISA Auth](https://github.com/yoonjonglyu/isa-auth)는 프레임워크 비종속 통합 인증 패키지다. 현재 README와 로컬 구조에서 core, isa-auth, server, mcp, demo 패키지가 확인된다. 문서상 social/developer/web3/identity 공급자를 통합하고 token exchange, 세션 관리, 권한 guard를 지원한다. 이 문서는 기존 README의 기능 선언을 근거로 한 연동 계획이며 구현·보안 검증이 끝났다는 의미가 아니다.

- ISA Auth: 애플리케이션이 여러 인증 공급자를 쉽게 사용하도록 연결하는 SDK/어댑터.
- OnlyOne: 고유 ID를 발급하고 OAuth/OIDC 인증을 제공하는 독립 공급자.
- 각 RP: 자기 서비스의 사용자·데이터·세션·권한·정책 관리.

OnlyOne은 ISA Auth의 장기적 `identity` 카테고리 중 독립 인증 제공자로 위치시킨다(최종 분류는 기존 taxonomy와 호환성을 검토해 결정). 이름은 `onlyone`. Google 등을 대체하도록 강제하지 않고 공급자 선택지 하나로 전파한다.

## 2. SDK 변경 제안

1. 기존 provider interface와 taxonomy에 OnlyOne 또는 generic OIDC discovery adapter 추가: issuer, clientId, redirectUri, scopes, type.
2. 표준 discovery 기반 authorization code + PKCE S256, state/nonce 검증 및 오류 표준화. 기존 `IsaAuth` facade와 버튼 렌더링 전략 유지.
3. `isa-auth-server`에서 토큰 교환 및 JWKS/issuer/audience 검증, 앱 자체 JWT나 HttpOnly BFF 세션 발급. RP 권한은 여전히 앱에서 처리.
4. 기존 OAuth 공급자 사용 코드는 변경하지 않는다. OnlyOne SDK를 별도 필수 의존성으로 만들지 않는다.
5. Vanilla/React/Vue/Svelte, 모바일 시스템 브라우저 사용 예제와 기존 서비스 계정 연결 예시. CLI나 native 앱 후속 예제.
6. 패키지 배포 전에 기존 auth provider의 회귀 테스트와 API 호환성 검사. OnlyOne SDK 연결 실패가 다른 provider 사용에 영향 없어야 함.

아래는 **구현할 API의 예시**로 현재 지원되거나 설치 가능한 API가 아니다.

```ts
const auth = new IsaAuth({
  storage: 'cookie',
  providers: {
    onlyone: {
      issuer: 'https://auth.example.com',
      clientId: 'app-a',
      callbackUrl: 'https://app-a.example.com/auth/callback',
      scopes: ['openid', 'profile'],
    },
    google: {
      clientId: 'GOOGLE_CLIENT_ID',
      callbackUrl: 'https://app-a.example.com/auth/google/callback',
    },
  },
});

await auth.signIn('onlyone');
```

웹에서 `storage: 'cookie'`는 실제 서버 BFF 세션 어댑터 구성과 함께 사용한다. 인증 코드 교환/토큰 검증은 공개 클라이언트 표준과 서버 구성에 맞추며 브라우저에 client secret을 배치하지 않는다.

## 3. 전파 전략

- ISA Auth의 문서·인증 플레이그라운드·설치 예제에 OnlyOne 버튼을 추가. 실제 공급자 가입과 테스트는 준비 이후 연결.
- 표준 OIDC라서 ISA Auth를 설치하지 않은 개발자도 기존 OIDC 클라이언트로 직접 연동 가능.
- 오픈소스 프로젝트에서 먼저 두 개의 테스트 RP로 시연하고, Ryuislabs의 실제 서비스는 사용자 데이터와 기존 로그인 영향을 검증한 이후 선택적으로 도입.
- 기존 서비스에서 OnlyOne 연결을 추가할 수 있는 명시적인 계정 연결 API/화면을 제공. 소유권 확인을 마친 뒤 기존 앱의 사용자 ID에 새 `(iss, sub)`를 연결. 사용자가 원치 않는 공급자 자동 삭제·계정 병합 없음.
- 신규 서비스는 익숙한 로그인 화면과 함께 독립 인증을 선택할 수 있게 한다. 강제 전환, 타 서비스의 차단 우회, 대량 계정 생성 조장, 다른 인증 수단 비방은 제외한다.

ISA Auth와 OnlyOne의 유지보수는 별도다. 기존 ISA Auth 공개 패키지의 코드 변경이나 npm 공개 배포는 아직 하지 않는다.
