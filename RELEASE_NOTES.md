# OMP Korean 19.4.1-ko.2 — 19.4.3 업데이트 오류 수정

19.4.3으로 업데이트할 때 새 ACP 모듈을 조기 UI 로딩으로 오판해 중단되던 문제를 수정했습니다.

**이 릴리즈는 업데이트 킷 수정판입니다. 동봉된 실행 파일은 `omp/19.4.1`이며, 설치 후 `omp update`를 실행하면 최신 공식 안정판을 기반으로 한국어판을 재빌드합니다. 19.4.3 실행 파일이 동봉된 배포본과 구분해 주세요.**

## 19.4.1-ko.1 공개판에서 달라진 점

- **19.4.3 업데이트 차단 수정:** ACP 인자 처리 모듈을 잘못 거부하던 원인을 해결했습니다. import 별칭·기본 import·namespace import와 안전한 로컬 의존성 변경을 지원합니다.
- **초기화 순서 보존:** 수명 관리 함수가 추가되거나 바뀌어도 파일명별 예외 없이 언어 초기화 뒤에 로드합니다. worker 반환 형태 변경을 처리하면서 메시지 등록 순서와 언어 초기화 순서를 유지합니다.
- **안전 검사 유지:** 조기 실행·모호한 의존성은 계속 거부하고, 업데이트 실패 시 기존 한국어 설치본을 보존합니다.
- **Windows 종료 잠금 처리 유지:** 새 daemon 구조에서도 임시 폴더의 `EBUSY`만 제한된 시간 동안 기다립니다. 다른 오류와 지속되는 잠금은 그대로 보고합니다.
- **언어팩 유지:** 영어·한국어 카탈로그는 각각 **10,789개 항목**이며 이전 공개판 대비 키·번역 값 변경은 없습니다. 일치하는 기존 번역은 한국어로, 변경·신규 문구는 최신 영어로 유지합니다. 사용자 언어팩·인증·설정·세션을 보존합니다.
- 기존 공개 Windows 설치기의 파일 공유 잠금 재시도와 실패 시 복원도 유지합니다.

## 설치 후 최신 버전으로 업데이트

Windows x64 — PowerShell 5.1 이상:

```powershell
irm "https://github.com/seojihun618-dotcom/omp-korean/releases/latest/download/install.ps1" | iex
```

설치 후 새 터미널에서:

```powershell
omp update
omp --version
```

macOS — Apple Silicon과 Intel 자동 선택:

```sh
curl -fL https://github.com/seojihun618-dotcom/omp-korean/releases/latest/download/install.sh -o install-omp-korean.sh
bash install-omp-korean.sh
export PATH="$HOME/.local/bin:$PATH"
omp update
omp --version
OMP_LANG=ko omp
```

기본 실행은 영어이며 한국어는 `OMP_LANG=ko`로 선택합니다. ZIP·tar.gz를 직접 사용할 때는 실행 파일과 `locales/`·`update/` 폴더를 함께 유지하세요. 기존에 실행 중인 OMP는 종료 후 다시 실행해야 새 실행 파일이 적용됩니다.

## 검증 범위

- **이번 게시의 실제 Windows 업데이트 검증:** 공개 `latest` 설치 주소에서 수정판을 설치한 뒤 `omp update`로 **19.4.1 → 19.4.3** 전환을 완료했습니다. 교체 후 한영 버전·도움말·스모크·업데이트 조회 **8개 명령**이 통과했고 외부 언어팩 해시가 유지됐습니다. 번역 4,061곳을 재적용했으며 변경된 36곳은 영어로 유지했습니다.
- **세 플랫폼 검증:** Windows x64·macOS Apple Silicon·macOS Intel의 빌드·설치·보존·복원 검사를 통과했습니다. 두 macOS 환경의 한국어·업데이트 회귀 검사는 각각 **107개 통과·기존 제외 1개·실패 0개**입니다. [최종 검증 결과](https://github.com/seojihun618-dotcom/omp-korean/actions/runs/47326484031)
- 최초 Mac 검사는 여러 하위 프로세스를 실행하는 한 항목이 5초 제한을 넘겨 중단됐고, Intel 재실행에서도 15초를 넘겼습니다. 최종 실행은 검사 단언과 제품 코드를 유지한 채 CI 실행 제한을 60초로 지정해 통과했습니다.
- 제공된 Windows ZIP의 17개 실행 시나리오와 오프라인 설치 회귀 검사를 다시 통과했습니다. 공개 세 플랫폼 매니페스트·체크섬과 12개 배포 파일 구성, 설치 시 사용자 PATH 보존도 확인했습니다.
- macOS의 실제 19.4.3 소스 업데이트 전환은 이번 게시에서 재실행하지 않았습니다. macOS 네이티브 설치 및 업데이트 회귀 검사와 Windows 실제 전환을 구분합니다.

- 제공된 배포 준비 기록에서 대상 검사 **83개·실패 0개**, 최종 ZIP 실행 시나리오 17개와 설치기 검사를 확인했습니다.
- 같은 기록에서 최종 ZIP의 업데이트 킷으로 격리 설치본과 실제 설치본을 **19.4.3**으로 업데이트했습니다. 한영 명령 8개씩, 외부 팩 3개 보존, 현재 버전에서 반복 업데이트 시 관리 파일 불변을 확인했습니다.
- 이번 게시의 플랫폼별 빌드·설치·보존·복원 결과는 [릴리즈 Actions](https://github.com/seojihun618-dotcom/omp-korean/actions/workflows/release.yml)에서 확인할 수 있습니다.
- 전체 TypeScript·Rust 검사와 실제 모델 요청은 이번 게시 검증에 포함되지 않습니다.
