# Rive Animation Web Control

Rive 벡터 캐릭터(Mia)를 웹에서 재생/제어하는 단일 페이지 뷰어입니다.

- 배경 위에 캐릭터를 해상도·화면비와 무관하게 고정 표시 (배경 `cover` 법칙에 맞춰 스케일)
- 스테이트 머신 기반 전환: Idle / Talking / Speaking
- 몸 모션은 부드럽게 블렌딩, 손/팔 스왑은 별도 레이어로 즉시 전환

## 실행

정적 파일이라 웹 서버로 열기만 하면 됩니다.

```bash
python3 -m http.server 8765
# http://localhost:8765/index.html
```

`index.html`이 로드 시 `resources/w1_rnb_state.riv`를 자동으로 불러옵니다.
(파일을 직접 드롭해서 다른 `.riv`를 테스트할 수도 있습니다.)

## 구성

- `index.html` — 뷰어 + 렌더링/제어 로직
- `resources/` — `bg.png`, `*.riv`

> 참고: `file://`로 열면 브라우저 보안 정책상 자동 로드(fetch)가 막힙니다. 반드시 웹 서버나 호스팅으로 여세요.
