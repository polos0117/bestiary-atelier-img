# bestiary-atelier-img

신수 공방(bestiary-atelier) 그림 저장소. 코드 저장소의 `tools/api-draw.cjs stage` 만 여기에 쓴다.

- `img/<신수>_<세계>_<화풍>_f.webp` — 세계 그림(1024×1536 · webp 품질 90). 원본 PNG 는 두지 않는다.
- `records/<신수>/<세계>.<화풍>-ui.json` — 그 그림의 지시문 · 생성 기록(우리 설계 `ours` / GPT 설계 `gpt_free`).
- 같은 이름은 덮지 않는다. 등록(`data/img.json`)은 코드 저장소의 `tools/register-images.py`.

**2026-12-09 부터 새 그림(webp)은 [bestiary-atelier-img-2](https://github.com/polos0117/bestiary-atelier-img-2) 의 `img/` 에 둔다** — 여기 img/ 는 약 830 MB(Pages 1 GB 한도)라 닫았다. 여기 img/ 에는 이미 등록된 이름의 교체만. 기록(`records/`)은 계속 여기 한 곳. 올리기 도구(`prompt-pack stage` · `stage-casual` · `api-draw stage`)가 알아서 나눈다.

<!-- Pages refresh: phoenix steampunk r2 selection 1 and casual 1-11,90; asset commit 9761211f795f21b54b6345ccdacdfcda38540bbe; 2026-12-09. -->
