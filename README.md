# 현장 30초 (driver-30s)

도로 위에서 30초 안에 판단해야 할 때 쓰는 무료 도구입니다.

- 사고·고장 대처 5단계 (`/accident/`)
- 계기판 경고등 32종 (`/warning/`)
- 고속도로 무료 견인 판정 (`/tow/`)
- 유류비 계산기 (`/fuel/`)
- 홈: 내 주변 기름값

## 주소

- https://zzghdwn0405-byte.github.io/driver-30s/

## 구조

- 정적 사이트입니다. 빌드 과정 없이 저장소 루트를 그대로 GitHub Pages(브랜치 `main`, `/`)로 배포합니다.
- `manifest.webmanifest`의 `id`는 `/driver-30s/`이고, `start_url`·`scope`는 `./`입니다.
- `sw.js`는 페이지·자료·아이콘을 미리 저장해 전파가 약한 곳에서도 열리게 합니다. 내용을 고치면 `VERSION`을 올려야 폰에 새 화면이 내려갑니다.

이전 주소였던 `https://zzghdwn0405-byte.github.io/car-tow-guide/driver-30s/`는 새 주소로 넘겨줍니다.
