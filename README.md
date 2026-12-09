# vscode 와 도커 연결중 있었던 문제점 정리

## 1. 문제 상황

dev container 확장 설치 및 이용을 시도했으나, 아래와 같은 문제가 발생함

<img width="962" height="612" alt="image" src="https://github.com/user-attachments/assets/34614966-bd6b-4c16-b8b8-ab2599cd3fb6" />

이에 대한 원인을 해결하기 위해 모든 설정을 재확인 함

<details>
  <summary>설정 로그</summary>

```
Windows PowerShell 5.1
Copyright (C) Microsoft Corporation. All rights reserved.

PS C:\Users\User> wsl --version
WSL 버전: 3.0.5.0
커널 버전: 6.18.58.1-1
WSLg 버전: 1.0.79
MSRDC 버전: 1.2.7391
Direct3D 버전: 1.611.1-81528511
DXCore 버전: 10.0.26100.1-240331-1435.ge-release
Windows 버전: 10.0.26300.9974
PS C:\Users\User> wsl --list --verbose
  NAME              STATE           VERSION
* Ubuntu            Running         2
  docker-desktop    Running         2
PS C:\Users\User> winver
PS C:\Users\User> code --version
1.149.1
b26542a094470aaf60ce086474e7ff20588b3d0f
x64
PS C:\Users\User> code --locate-shell-integration-path powershell
Error using --locate-shell-integration-path: Invalid shell type
PS C:\Users\User> code --list-extensions --show-versions | Select-String 'ms-vscode-remote\.remote-wsl|ms-vscode-remote\.remote-containers'

ms-vscode-remote.remote-containers@0.486.0
ms-vscode-remote.remote-wsl@1.104.7


PS C:\Users\User> Get-WindowsOptionalFeature -Online -FeatureName Microsoft-Windows-Subsystem-Linux


FeatureName      : Microsoft-Windows-Subsystem-Linux
DisplayName      : Linux용 Windows 하위 시스템
Description      : Windows에서 네이티브 사용자 모드 Linux 셸 및 도구를 실행하기 위한 서비스와 환경을 제공합니다.
RestartRequired  : Possible
State            : Disabled
CustomProperties :
                   ServerComponent\Description : Windows에서 네이티브 사용자 모드 Linux 셸 및 도구를 실행하기 위한 서비스와 환
                   경을 제공합니다.
                   ServerComponent\DisplayName : Linux용 Windows 하위 시스템
                   ServerComponent\Id : 1033
                   ServerComponent\Type : Feature
                   ServerComponent\UniqueName : Microsoft-Windows-Subsystem-Linux
                   ServerComponent\Deploys\Update\Name : Microsoft-Windows-Subsystem-Linux




PS C:\Users\User> Get-WindowsOptionalFeature -Online -FeatureName VirtualMachinePlatform


FeatureName      : VirtualMachinePlatform
DisplayName      : 가상 머신 플랫폼
Description      : 가상 머신용 플랫폼 지원 사용
RestartRequired  : Possible
State            : Enabled
CustomProperties :
```

| 항목                             | 확인 결과          | 판단       |
| ------------------------------ | -------------- | -------- |
| WSL                            | 3.0.5.0        | 실행 중     |
| Ubuntu                         | WSL 2, Running | 정상 실행    |
| docker-desktop                 | WSL 2, Running | 실행 중     |
| VirtualMachinePlatform         | Enabled        | 활성화됨     |
| Dev Containers                 | 0.486.0        | 설치됨      |
| WSL 확장                         | 1.104.7        | 설치됨      |
| Windows Subsystem for Linux 기능 | Disabled       | 추가 확인 필요 |

</details>

도커 관련 구성 프로그램인 wsl, ubuntu, vscode, docker desktop 은 정상적으로 설치가 된 상태이며, 터미널 상으로는 컨테이너가 잘 실행 되었었음

<details>
  <summary>과거 도커 이미지 목록 스크린샷</summary>

  <img width="1505" height="551" alt="image" src="https://github.com/user-attachments/assets/7c5b9d53-a75a-43b4-b58e-5fdb9ed27ede" />

</details>

또한 사용된 [Dev Containers](https://marketplace.visualstudio.com/items?itemName=ms-vscode-remote.remote-containers) vscode 확장 프로그램은 추가적인 의존을 가지지 않았음

해당 확장의 [시연 영상](https://www.youtube.com/watch?v=b1RavPr_878) 에서도 별다른 확장을 전혀 설치하지 않은 채 즉시 실행하는 화면을 보여줌

그러나 영상과 동일하게 `dev containers : try a dev container sample` 실행 했음에도 다른 결과를 보임

`Dev Containers` 확장을 사용하기 전에 wsl 및 ubuntu 의 사용 및 실행은 정상적으로 진행 되었으므로, 이는 vscode 혹은 docker desktop 프로그램의 문제라고 가정함

따라서 가능한 문제 상황들은 다음과 같음

1. vscode가 정상적으로 현재의 docker desktop 과 연결되어있지 않음
2. vscode 혹은 docker desktop의 설정 파일 문제
3. 
