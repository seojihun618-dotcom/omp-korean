# OMP Korean 19.3.0-ko.1

공식 OMP **19.3.0** 기반으로 갱신했습니다. 새 CLI 초기화 구조로 인해 한국어 소스 업데이트가 중단되던 문제를 수정하고, Windows의 임시 daemon 폴더 잠금 처리를 복원했습니다.

## 19.2.1 공개판에서 달라진 점

- **한국어 업데이트 호환성 수정:** `Latest CLI loads UI before the worker dispatch boundary` 오류를 일으키던 프레임 수명 관리 import를 처리합니다. 검토한 정리 함수는 worker 분기와 언어팩 초기화 뒤에 로드하며, 작업자 메시지 등록 순서와 다른 조기 UI 로딩 검사는 유지합니다.
- **업데이트 킷 동기화:** 번역 재적용 스크립트와 배포용 업데이터 번들을 함께 갱신했습니다. 한국어 업데이트가 실패하면 공식 영어 실행 파일로 대체하지 않고 기존 설치본을 보존합니다.
- **Windows 정리 처리 복원:** 새 daemon import 구조에서도 임시 폴더의 `EBUSY` 잠금을 최대 10초 기다립니다. 다른 오류는 그대로 전달하며 최신 `spawnBreakaway` 동작은 유지합니다.
- **번역 적용 현황:** 영어·한국어 외부 카탈로그는 각각 **10,789개 항목**으로, 기존 키와 번역 값은 변경하지 않았습니다. 최신 원본과 일치하는 번역 위치 **4,773곳**을 재적용하며 이전 163곳은 최신 영어 원문으로 남깁니다. 이는 화면의 미번역 문구 수가 아닙니다.
- **배포 유지보수:** 최신 네이티브 의존성의 라이선스 고지를 반영했습니다. 기존 공개 Windows 설치기의 일시적인 파일 공유 잠금 재시도와 실패 시 복원도 유지합니다.

## 설치 및 업데이트

Windows x64 — PowerShell 5.1 이상:

```powershell
irm "https://github.com/seojihun618-dotcom/omp-korean/releases/latest/download/install.ps1" | iex
```

macOS — Apple Silicon과 Intel을 자동 구분합니다:

```sh
curl -fL https://github.com/seojihun618-dotcom/omp-korean/releases/latest/download/install.sh -o install-omp-korean.sh
bash install-omp-korean.sh
export PATH="$HOME/.local/bin:$PATH"
OMP_LANG=ko omp
```

설치 후 버전은 **`omp/19.3.0`**입니다. 기본 실행은 영어이며 한국어는 `OMP_LANG=ko`로 선택합니다. 기존 사용자 언어팩·인증·설정·세션은 보존합니다. ZIP·tar.gz를 직접 사용할 때는 실행 파일과 `locales/`·`update/` 폴더를 함께 유지하고, 실행 중인 OMP는 종료 후 다시 실행하세요.

## 검증 범위

- **이번 게시 검증:** Windows x64·macOS Apple Silicon·macOS Intel의 네이티브 빌드와 설치·보존·복원 검사를 모두 통과했습니다. 두 macOS 환경에서는 한국어·업데이트 회귀 검사 **92개씩, 실패 0개**를 확인했습니다. [이번 릴리즈 검증 결과](https://github.com/seojihun618-dotcom/omp-korean/actions/runs/46228355669)
- 제공된 Windows ZIP의 **17개 실행 시나리오**와 오프라인 설치 회귀 검사를 다시 실행해 통과했습니다.
- 공개 최신 주소의 세 플랫폼 매니페스트·체크섬과 **12개 배포 파일** 구성을 확인했습니다. 공개 Windows 설치기로 실제 설치한 버전은 **`omp/19.3.0`**이며 사용자 PATH가 유지됨을 확인했습니다.

- 제공된 배포 준비 기록에서는 대상 검사 86개 중 85개가 기본 제한에서 통과했고, 5초를 넘긴 동적 표시 어댑터 검사 1개는 명시적 15초 제한으로 재실행해 통과했습니다.
- 같은 기록에서 격리된 19.2.1 설치본의 실제 `omp update`와 최종 ZIP의 `omp update --force`가 재빌드·검증·교체까지 완료됐습니다. 외부 언어팩 보존과 Windows 정리 처리를 확인했습니다.
- 최종 번역 기준을 깨끗한 공식 소스에 두 번 적용한 기록에서 두 번째 변경 파일은 0개였고 대상 파일 320개의 해시가 같았습니다.
- 이번 게시의 플랫폼별 빌드·설치·보존·복원 결과는 [릴리즈 Actions](https://github.com/seojihun618-dotcom/omp-korean/actions/workflows/release.yml)에서 확인할 수 있습니다.
- 전체 TypeScript·Rust 검사와 실제 모델 요청은 이번 게시 검증에 포함되지 않습니다.

[공식 원본 변경 비교](https://github.com/can1357/oh-my-pi/compare/b55cd1bb664d8ab46ddc77f2a34eb47555dbf1ac...828ffec8b1250c7da95df78d6ce27857ae9a8df7)
