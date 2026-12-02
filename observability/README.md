# observability (분리됨)

이 폴더의 관측 스택(Tempo, Prometheus, Alertmanager, Loki, Alloy, Grafana)은 봇 저장소에서 별도 비공개 저장소로 분리했다.
여기 있는 파일은 분리 직전의 모습을 참고용으로 남겨 둔 것이며 더 이상 갱신하지 않는다.

- 봇은 지금도 같은 방식(OTLP 트레이스와 메트릭, JSON 로그)으로 신호를 내보낸다.
- 구성 그림은 `docs/architecture.png`에 있다.
