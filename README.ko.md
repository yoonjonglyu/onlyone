# OnlyOne

[English](README.md)

> 하나의 정체성. 독립적인 서비스. 자유로운 연결.
> One enduring identity. Independent services.

OnlyOne은 **인증만 제공하는 독립 OAuth 2.0 / OpenID Connect(OpenID Provider) 서비스**다. ISA Auth가 다양한 인증 공급자를 연결하는 패키지라면, OnlyOne은 그 생태계가 직접 제공하는 장기적인 독립 인증 공급자다.

## 왜 만드는가

하나의 소셜 로그인에 모든 서비스를 연결할 때, 공급자가 계정을 정지하거나 접근을 막으면 외부 서비스에도 로그인할 수 없게 될 수 있다. 외부 서비스의 계정 자체가 반드시 삭제되거나 정지되는 것은 아니지만, 인증 수단이 단일하면 사실상 연쇄적인 접근 상실이 발생한다. OnlyOne은 신원과 로그인 수단, 서비스별 접근 권한을 분리한다.

- 한 서비스에서 차단되더라도 OnlyOne 정체성과 다른 연결 서비스는 그대로 유지.
- Google 등 외부 공급자를 사용하지 않아도 직접 가입·인증·복구 가능.
- 사용자 식별자는 이메일, 비밀번호, 기기 및 외부 공급자 변경과 무관하게 유지.
- 사용자는 연결·동의·해제·복구·삭제를 직접 관리.
- 서비스 자체는 인증 이외의 소셜·콘텐츠·결제·평판·권한 관리 사업으로 확장하지 않는다.

**설계 단계 (v0.1).** 아직 운영 서비스나 구현·보안 인증·가용성 보장은 아니다.

## 문서

1. [철학과 제품 원칙](docs/ko/PHILOSOPHY.md)
2. [시스템 아키텍처 및 데이터](docs/ko/ARCHITECTURE.md)
3. [보안 및 지속성 설계](docs/ko/SECURITY_AND_CONTINUITY.md)
4. [ISA Auth 통합 및 전파](docs/ko/ISA_AUTH_INTEGRATION.md)
5. [프로토타입 및 검증 계획](docs/ko/PROTOTYPE.md)
6. [개발 로드맵과 결정 사항](docs/ko/ROADMAP.md)

기존 저장소의 Apache-2.0 라이선스를 유지한다. 코드 구현·공개 배포·실사용 자격 증명 수집은 별도 승인 이후 진행한다.
