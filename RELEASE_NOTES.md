# OMP Korean 19.8.14-ko.1

이번에는 **19.8.14 실행 파일을 바로 설치**합니다. 이전 수정판과 달리 설치 후 별도로 `omp update`를 실행할 필요가 없습니다. `omp --version`으로 `omp/19.8.14`를 확인하세요.

## 19.4.1-ko.2 이후 변경 사항

- **업데이트 호환성 개선** — 공식 OMP에서 관리형 설치 검사 순서나 변수명이 바뀌어도 보호 동작이 확인되면 업데이트를 계속합니다.
- **교체 전 두 가지 설치 방식 확인** — 새 실행 파일로 관리형 설치의 안내와 포터블 설치의 잘못된 정보 거부 동작을 확인합니다. 하나라도 실패하면 기존 실행 파일을 유지합니다.
- **한국어 표시 범위** — 영어·한국어 언어팩은 각각 10,789개 항목으로 이전 공개판과 같습니다. 문구와 문맥이 일치하는 번역을 적용하고 새 문구와 바뀐 문구는 영어 원문으로 표시합니다.

## 설치

Windows x64에서는 PowerShell 5.1 이상에서 실행하세요.

```powershell
irm "https://github.com/seojihun618-dotcom/omp-korean/releases/latest/download/install.ps1" | iex
```

설치 후 새 터미널에서 한국어로 실행하려면 `$env:OMP_LANG = "ko"`를 입력한 다음 `omp`를 실행하세요.

macOS에서는 Apple Silicon과 Intel을 자동으로 구분합니다.

```sh
curl -fL https://github.com/seojihun618-dotcom/omp-korean/releases/latest/download/install.sh -o install-omp-korean.sh
bash install-omp-korean.sh
export PATH="$HOME/.local/bin:$PATH"
OMP_LANG=ko omp
```

기본 실행 언어는 영어입니다. 직접 압축을 풀어 사용할 때는 실행 파일과 `locales/`, `update/`를 같은 폴더에 두세요. 이미 실행 중인 OMP는 다시 시작하세요.

[이전 한국어판과 비교](https://github.com/seojihun618-dotcom/omp-korean/compare/v19.4.1-ko.2...v19.8.14-ko.1) · [공식 원본 변경 내역](https://github.com/can1357/oh-my-pi/compare/4d358eb90b1805528527240c7819dfe32edd3263...b5d5c0788df0edc83b960a1765eae2158de9b53e)
