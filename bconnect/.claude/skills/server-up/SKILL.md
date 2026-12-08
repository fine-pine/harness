---
name: server-up
description: 로컬 FE · BE 서버 기동·중지, 워크트리 식별
---

# 로컬 서버 기동

## BE 서버 (Spring Boot)

1. 포트 선택 : 8080부터 1씩 올리며 LISTENING 상태가 아닌 첫 포트 사용
2. 서버 가동 : `cd <워크트리>/apps/api && SERVER_PORT=<BE포트> ./gradlew bootRun`
3. 서버 가동 확인 : `localhost:<BE포트>/actuator/health`가 `UP` 될 때까지 풀링 (최대 3분)
4. 안내 :
   - `local` 프로필 : 서버 · Bruno 테스트
   - Bruno 문서에서 OTP 시드 데이터 확인 (회원가입 · 로그인용)
   - 동적으로 생성된 데이터는 서버 로그 또는 H2 콘솔로 확인

## FE 서버 (Next.js)

1. 환경변수 로드 : 앱 디렉터리에서 `eval "$(direnv export bash)"`
   - `.envrc is blocked` 출력시 사용자에게 `direnv allow` 요청
2. 서버 가동 : 앱 디렉터리에서 BE 포트를 주입해 실행
   - `NEXT_PUBLIC_API_URL=http://localhost:<BE포트> API_URL=http://localhost:<BE포트> pnpm dev`
   - career · plan 동일
3. 포트 확인 :
   - 3000이 사용 중이면 Next.js가 다음 포트를 자동 선택 (최대 10회)
   - 로그의 `Local:` 줄에서 실제 포트 확인 후 URL 보고
   - 로컬은 MSW mock 자동 적용

## 서버 식별·중지

- 워크트리 · 포트 식별이후 종료
- 서버 종료는 사용자 명시적인 요청 시에만 허용
