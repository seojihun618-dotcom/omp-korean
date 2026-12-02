# OMP Korean 19.4.1-ko.1

공식 OMP **19.4.1** 기반으로 갱신했습니다. HTML 뷰어 메타데이터 생성 방식 변경으로 업데이트가 실패하던 문제와 새 Windows 네이티브 패키지 파일명에 대한 호환성을 수정했습니다.

## 19.3.0 공개판에서 달라진 점

- **소스 업데이트 실패 수정:** 빌드 시 생성하도록 바뀐 `viewer.generated.json`을 번역 적용 전 공식 원본 소스에서 준비합니다. 뷰어와 무결성 정보를 함께 생성해 공식 호스팅 파일의 해시를 유지합니다.
- **Windows 네이티브 패키지 호환성:** 새 파일명 `pi_natives.win32-x64.node`를 지원합니다. 기존 baseline·modern 파일명 지원과 정확한 패키지 버전·SHA-512 검증도 유지합니다. macOS 빌더도 Intel 단일 파일명에 대응합니다.
- **배포 빌더 동기화:** Windows·macOS 빌더에 번역 전 뷰어 생성 절차를 반영했습니다. 의존성 설치 시 임의의 설치 스크립트를 실행하지 않는 보호를 유지합니다.
- **언어팩 유지:** 영어·한국어 외부 카탈로그는 각각 **10,789개 항목**이며, 이전 공개판 대비 키 추가·삭제와 기존 번역 값 변경은 없습니다. 기존 번역은 문구와 문맥이 일치하는 위치에만 적용하며 변경된 화면은 최신 원본을 유지합니다.
- **설치 보존:** 업데이트 실패 시 기존 한국어 설치본을 보존하며, 외부 언어팩·인증·설정·세션을 유지합니다. 기존 공개 Windows 설치기의 파일 공유 잠금 재시도와 실패 시 복원도 유지합니다.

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

설치 후 버전은 **`omp/19.4.1`**입니다. 기본 실행은 영어이며 한국어는 `OMP_LANG=ko`로 선택합니다. ZIP·tar.gz를 직접 사용할 때는 실행 파일과 `locales/`·`update/` 폴더를 함께 유지하세요. 실행 중인 OMP는 종료 후 다시 실행해야 새 버전을 사용합니다.

## 검증 범위

- **이번 게시 검증:** Windows x64·macOS Apple Silicon·macOS Intel의 네이티브 빌드와 설치·보존·복원 검사를 모두 통과했습니다. 두 macOS 환경에서는 한국어·업데이트 회귀 검사 **92개씩, 실패 0개**를 확인했습니다. [이번 릴리즈 검증 결과](https://github.com/seojihun618-dotcom/omp-korean/actions/runs/46818107924)
- 제공된 Windows ZIP의 **17개 실행 시나리오**와 오프라인 설치 회귀 검사를 다시 실행해 통과했습니다.
- 공개 최신 주소의 세 플랫폼 매니페스트·체크섬과 **12개 배포 파일** 구성을 확인했습니다. 공개 Windows 설치기로 실제 설치한 버전은 **`omp/19.4.1`**이며 사용자 PATH가 유지됨을 확인했습니다.

- 제공된 배포 준비 기록에서는 대상 소스 검사 111개, 최종 ZIP의 실행 시나리오 17개와 오프라인 설치기 회귀 검사가 통과했습니다.
- 같은 기록에서 깨끗한 공식 19.4.1 소스에 번역 기준을 두 번 적용했으며 두 번째 변경 파일은 0개, 파일 12,010개의 해시는 동일했습니다.
- 같은 기록에서 ZIP의 업데이터를 사용한 실제 `omp update --force`가 완료됐고, 외부 언어팩과 번역 전 원본에서 생성한 뷰어 메타데이터가 유지됐습니다.
- 이번 게시의 플랫폼별 빌드·설치·보존·복원 결과는 [릴리즈 Actions](https://github.com/seojihun618-dotcom/omp-korean/actions/workflows/release.yml)에서 확인할 수 있습니다.
- 전체 TypeScript·Rust 검사와 실제 모델 요청은 이번 게시 검증에 포함되지 않습니다.

[공식 원본 변경 비교](https://github.com/can1357/oh-my-pi/compare/828ffec8b1250c7da95df78d6ce27857ae9a8df7...4d358eb90b1805528527240c7819dfe32edd3263)
