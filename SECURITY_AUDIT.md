# 보안 점검 보고서 — OpenMAIC

- 점검일: 2026-11-08
- 점검자: Won의 Instinct 에이전트 (자동 점검, 코드 수정 없이 문서화만 수행)
- 종합 등급: 🟢 양호
- 공개 범위: public

## 점검 방법
1. 전체 git 이력 대상 시크릿 스캔 (모든 브랜치·커밋의 모든 blob): AWS/GitHub/OpenAI/Slack/Google/Stripe/Telegram/Discord 토큰, 개인키 블록, DB 연결 문자열, 하드코딩 비밀번호 패턴, 민감 파일명(.env, .pem, .key 등).
2. 발견 항목은 원문을 열어 실제 비밀인지 테스트 픽스처/플레이스홀더인지 수동 분류.
3. 레포 설정 점검: Dependabot 알림, 브랜치 보호, 기존 SECURITY.md 유무.
4. 의존성 매니페스트 확인 + 주요 패키지(Next.js 등) 잠금 버전의 알려진 취약점 스팟 체크.

> 주의: 이 파일에는 어떤 비밀값도 전문으로 기록하지 않았습니다(마스킹 처리).

## 결과 요약
전체 이력(13,452개 오브젝트) 스캔에서 실제 유출로 확인된 비밀값 없음.

## 상세
- 다수의 `postgres://` 연결 문자열: 전부 CI/로컬 개발용 기본값 (`openmaic:***@localhost`, `.env.example`, 문서 예시) — 양호.
- 테스트 코드의 `sk-...` 문자열: 전부 테스트 픽스처(가짜 키) — 양호.
- 87개 `.env.example` 블롭: 예시 파일이며 플레이스홀더만 포함.
- Dependabot 비활성화, main 브랜치 보호 규칙 없음(public 레포라 설정 가능).

## 기존 SECURITY.md 검토 (덮어쓰지 않음)
- 기존 파일은 원본 프로젝트(THU-MAIC/OpenMAIC)의 신고 정책을 그대로 가리킴.
- 갭: 이 포크 소유자에게 연락할 경로가 없고, 보고 링크가 원본 레포의 Security 탭으로 향함. 포크 자체를 운영/배포한다면 소유자 연락처 명시 권장.

## 권고
1. Dependabot alerts + security updates 활성화 (Settings → Advanced Security) — 현재 전 레포 비활성화.
2. `.env*`, `*.log`, 크롤링 산출물은 커밋 금지 (gitignore 점검).
3. 비밀값은 코드가 아니라 환경변수/시크릿 매니저로.
4. public 전환 전 전체 이력 시크릿 스캔 필수.
