# 릿지레이서 3D 3DS 한국어 패치 v1.0

배포일: 2026-12-31\
대상: 일본판 リッジレーサー３Ｄ — CTR-P-ARRJ, 타이틀 버전 v1.2.0

배포 ZIP에는 원본이나 패치 완료 롬이 포함되지 않습니다. 정품에서 추출한 일본판 게임 파일이 필요합니다.

## 지원 원본

아래는 패치 결과를 대조할 때 사용한 일본판 원본 .cia입니다(암호화된 상태).

| 파일 | 크기(바이트) | MD5 | SHA-256 |
|---|---|---|---|
| `0004000000032800` (.cia) | 810,574,848 | 2d5352b09563ddeb39e7f71f909e5876 | 608eba85588f4e79c19d1dadbd17baabdf3dd0bf63b4966341c003df026d2a71 |

덤프 도구나 파일 형식(.cia, .3ds)에 따라 파일 전체의 해시는 달라질 수 있습니다. 패치 도구는 안의 파일을 아래 SHA-256으로 판별합니다.

| 파일 | 크기(바이트) | SHA-256 |
|---|---|---|
| `romfs/xpkfile/rls_LocalizeMessage_jpn.xpk` | 462,592 | 28f7d3013ab350d4c41ff97ae281996e89560fcac48843265f1a220793bcf775 |
| `romfs/xpkfile/rls_xpk_menu.xpk` | 72,767,272 | ca840257cf6c67ae8284f73dbc61f63247362b71ce6ae6613ec77b7469ef13b6 |
| `romfs/xpkfile/rls_xpk_game.xpk` | 261,188,984 | 91c51157dc6d3c8ddfc15b4c178dd86c1ccbd94f3e088ea64c093141a70085a8 |
| `exefs/code.bin`(압축 푼 것) | 2,932,736 | a47cf6597a163054a519d9ccaaece11457164ff34e330f625e23c7ff89c2f92c |

## 패치 결과

위의 원본을 넣고 4번을 선택하면 다음 롬이 만들어집니다.

| 파일 | 크기(바이트) | SHA-256 |
|---|---|---|
| RidgeRacer3D_KR_v1.0.3ds | 812,081,152 | 131e7c2d81a878c7451d97645ae5e3356e92c9330a99a9e37fe57be3ef767dab |

원본을 덤프하거나 복호화한 도구에 따라 파일 사이 빈칸의 값이 달라 롬 전체의 해시가 다를 수 있습니다. 이때도 안의 파일은 모두 검사합니다. Luma3DS·Azahar/Citra용 폴더의 파일은 다음과 같습니다.

| 파일 | 크기(바이트) | SHA-256 |
|---|---|---|
| `romfs/xpkfile/rls_LocalizeMessage_jpn.xpk` | 2,310,912 | e62fed5c51e8bd118da1c424f648a6d9facd52d5bea3dfff24a58cd97d6e97ce |
| `romfs/xpkfile/rls_xpk_menu.xpk` | 72,426,408 | 5b9a417175bb5ef46b161e65e37d94acb75c3eff78eaf5e4470c3cd724a58574 |
| `romfs/xpkfile/rls_xpk_game.xpk` | 261,192,152 | d7a27259a3b1841e2b6549b2704fb25efe17907c8454db4d167372449befbf33 |
| `code.ips` (1번 Luma3DS용) | 53 | 91dda66358343894552b068497709233239b566efb0d9f08ebef74d1abe3d908 |
| `code.ips` (2번 Azahar/Citra용) | 17 | c511b92a26a738f649ede52ce5458c94e9ee55d878994ba0a7ea21628edc6e0c |

Luma3DS에서는 `code.ips`를 타이틀 ID 폴더 바로 아래에, Azahar/Citra에서는 그 안의 `exefs/code.ips`에 둡니다.

## 배포 파일

| 파일 | 크기(바이트) | SHA-256 |
|---|---|---|
| RR3D_KR_Patch_v1.0.zip | 14,222,531 | 3e00b317ba7ac8aedc14549f2f682682325afe53a911fb99898f01735eaf72bb |
| RR3D_한글패치_v1.0.exe | 14,391,822 | cb9ce013d388028f63d26b56b079565691bb175b4a85a697b2d4097a1ed9e307 |
| 설치_안내.txt | 5,996 | 1febb80b14c6c32016ed51b8171431e6cffcd85f45630f4bc44b66818c0f1e72 |
| 제3자_라이선스.txt | 1,578 | 10908dc9dcc143e654510c9bcff3fab54e92854fe7e507dca8db83ad6ce768f2 |
| RELEASE_NOTES.md | 10,715 | a76ace3191f63e3fc4e6d0319c8e0fd0c3475ee10da088a92dbffd50d857ed92 |

`RR3D_KR_Patch_v1.0.zip`에는 Windows 패치 도구(`RR3D_한글패치_v1.0.exe`), 설치 안내(`설치_안내.txt`), 배포문(`RELEASE_NOTES.md`), 제3자 라이선스(`제3자_라이선스.txt`)가 들어 있습니다.

## 그랑프리 오류 수정

일본판 원본에는 그랑프리에 들어갈 때 게임이 꺼지거나 그림이 흰 상자로 나오는 오류가 있습니다. 그림과 모델을 읽는 순서를 관리하는 코드에서 읽을 차례를 잃어버리는 것이 원인입니다. 이 패치는 그 명령 하나(4바이트)를 고쳤습니다.
