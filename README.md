# shortify-api

[Shortify](https://github.com/judgerTH/shortify)의 조회 API 서버입니다. 지금은 운영하지 않습니다.

**담당:** 본인

- 하루치 요약 기사를 시간대별로 묶은 타임라인과 분위기 점수 조회 API
- 기사 좋아요·댓글 API
- 30초마다 현재 단계를 확인해 바뀔 때만 SSE로 알리는 실시간 타임라인
- Swagger 문서, 공통 응답·예외 처리, GitHub Actions → SSH → docker compose 배포

![Shortify 구조](https://raw.githubusercontent.com/judgerTH/shortify/main/docs/architecture.svg)

전체 설명은 [shortify README](https://github.com/judgerTH/shortify)를 보세요.
