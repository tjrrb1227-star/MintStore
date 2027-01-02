# 🌿 민트 스토어 (MintStore) — 공개 배포 저장소

개인용 안드로이드 앱 스토어 **민트 스토어**의 공개 배포 저장소입니다.
**소스코드는 여기에 없습니다.** 이 저장소에는 앱 카탈로그(`apps.json`), 다운로드 안내 페이지(`index.html`), 그리고 GitHub Releases의 APK 에셋만 있습니다.

- 📱 웹 다운로드 페이지: https://tjrrb1227-star.github.io/MintStore/ (또는 `index.html`을 그대로 열기)
- 📦 카탈로그(JSON): https://raw.githubusercontent.com/tjrrb1227-star/MintStore/main/apps.json
- 🛠 앱 소스: 비공개 저장소 `tjrrb1227-star/MintStore-App` (앱별 소스 `BudsWalkie`, `LingoBattle`, `CarLinkMirror`, `CarDash`, `SmartMute`도 비공개/별도 보관)
- 🚫 광고 없음 · 결제 없음 · 추적 없음 · 모든 앱 무료

## 수록 앱

| 앱 | 패키지 | 버전 | Release 태그 | APK |
|---|---|---|---|---|
| 🛍️ 민트 스토어 | `kr.co.mintstore.app` | v1.2.1 (코드 6) | `mintstore-v1.2.1` | `MintStore-v1.2.1.apk` |
| 🧠 브레인배틀 | `kr.co.lingobattle.app` | v2.1.1 (코드 11) | `lingobattle-v2.1.1` | `BrainBattle-v2.1.1.apk` |
| 📻 버즈 무전기 | `kr.co.budswalkie.app` | v1.3.1 (코드 5) | `budswalkie-v1.3.1` | `BudsWalkie-v1.3.1.apk` |
| 🔇 스마트 무음벨소리 | `kr.co.smartmute.app` | v1.2.1 (코드 4) | `smartmute-v1.2.1` | `SmartMute-v1.2.1.apk` |
| 📡 카링크 미러 | `kr.co.carlink.app` | v1.1.0 (코드 3) | `carlink-v1.1.0` | `CarLinkMirror-v1.1.0.apk` |
| 🚘 카대시 | `kr.co.cardash.app` | v1.0.0 (코드 1) | `cardash-v1.0.0` | `CarDash-v1.0.0.apk` |

> 정확한 최신 버전·해시는 항상 [`apps.json`](./apps.json)이 기준입니다.
>
> ✨ **v1.2.0부터**: 민트 스토어 앱에서 앱 카드를 탭하면 플레이 스토어 스타일 **앱 상세 화면**이 열리고, `screenshots`에 등록된 미리보기 이미지를 가로 갤러리·전체 화면 확대로 볼 수 있습니다. 웹 스토어(`index.html`)에서도 앱 카드 안에서 미리보기 이미지를 가로로 넘겨 보거나 클릭해 크게 볼 수 있습니다. (앱별 미리보기 이미지는 `assets/screenshots/<id>/1~3.png` — 540×960)
>
> 👆 **v1.2.1부터**: 앱 상세 화면의 미리보기 갤러리가 **1장씩 딱딱 스냅되는 스와이프 캐러셀**(오른쪽에 다음 카드가 살짝 비침, 아래 페이지 점 `● ○ ○`)로 바뀌었고, 전체 화면 확대 뷰어도 **좌우로 휙휙 스와이프**해서 넘길 수 있습니다. 웹 스토어의 미리보기 가로 스트립에는 `scroll-snap` 이, 라이트박스에는 터치 좌우 스와이프가 적용되었습니다.

## 설치 방법 (친구 폰에서도 바로)

1. 폰 브라우저에서 https://tjrrb1227-star.github.io/MintStore/ 를 열거나, 받고 싶은 앱의 APK 링크를 엽니다.
2. 내려받은 APK를 열고 **출처를 알 수 없는 앱 설치**를 허용한 뒤 설치합니다.
3. **민트 스토어** 앱을 설치하면 새 버전 확인·다운로드·업데이트(수동/자동), 스토어 자체 업데이트를 한 곳에서 할 수 있습니다.

- 앱들은 앱 전용 고정 서명키로 서명되어 있어, 새 버전이 나와도 삭제하지 않고 덮어 설치됩니다.
- GitHub 토큰이나 로그인은 필요 없습니다.
- 🧠 **브레인배틀 친구 초대 링크**: `https://tjrrb1227-star.github.io/MintStore/invite.html?code=<6자리>&name=<닉네임>` (방 코드가 있으면 `&room=...&hostLang=...&oppLang=...`) — 앱이 없어도 초대 카드에서 무료 설치·코드 복사를 안내하고, 버튼을 누르면 `brainbattle://` 딥링크로 앱이 열립니다. (광고·추적 없음)

## apps.json 스키마 (`storeVersion: 1`)

```json
{
  "storeVersion": 1,
  "updatedAt": "2027-01-01T11:00:00+09:00",
  "apps": [
    {
      "id": "lingobattle",
      "name": "브레인배틀",
      "packageName": "kr.co.lingobattle.app",
      "category": "학습 · 게임",
      "iconEmoji": "🧠",
      "color": "#2563EB",
      "versionName": "2.1.1",
      "versionCode": 11,
      "summary": "총 12개 과목(언어 6 + 음악·수학·체스·장기·오목·바둑) 3D 학습 + 1:1 채팅·원탭 친구 초대 링크 (광고 없음)",
      "changelog": "v2.1.1 — [🔗 초대 링크 공유]로 보낸 링크를 누르면 앱에서 [✅ 친구 추가하고 신청 보내기] 한 번으로 친구가 돼요. 앱이 없으면 초대 링크 페이지에서 무료 설치·코드 복사를 할 수 있어요. 연락처 초대와 방 공유 문구에도 초대 링크가 자동으로 들어가요!",
      "changes": [
        {
          "type": "feature",
          "text": "원탭 친구 초대 링크(카톡·문자) 추가 — 링크 누르면 바로 친구 추가!"
        },
        {
          "type": "feature",
          "text": "초대 링크 웹 랜딩 페이지(앱 미설치 친구 무료 설치·코드 복사 지원)"
        },
        {
          "type": "improve",
          "text": "연락처 초대·방 코드 공유 문구에 초대 링크 자동 포함"
        }
      ],
      "screenshots": [
        "https://raw.githubusercontent.com/tjrrb1227-star/MintStore/main/assets/screenshots/lingobattle/1.png",
        "https://raw.githubusercontent.com/tjrrb1227-star/MintStore/main/assets/screenshots/lingobattle/2.png",
        "https://raw.githubusercontent.com/tjrrb1227-star/MintStore/main/assets/screenshots/lingobattle/3.png"
      ],
      "apkUrl": "https://github.com/tjrrb1227-star/MintStore/releases/download/lingobattle-v2.1.1/BrainBattle-v2.1.1.apk",
      "sha256": "078e6ee5f57e4bfb8a652d8385033aeced48d0e1e078777ae83acb2bc52af6ae",
      "sizeBytes": 2957213,
      "updatedAt": "2027-01-01"
    }
  ]
}
```

### 필드 설명

| 필드 | 설명 |
|---|---|
| `storeVersion` | 카탈로그 스키마 버전 (현재 `1`) |
| `updatedAt` | 카탈로그 갱신 시각 (ISO 8601) |
| `id` | 앱 고유 ID (파일명·태그에 사용, 영문 소문자) |
| `name` / `packageName` | 표시 이름 / 안드로이드 패키지명 (설치 감지 기준) |
| `category` / `iconEmoji` / `color` | 카드에 표시할 분류·이모지·배경색(`#RRGGBB`) |
| `versionName` / `versionCode` | 새 버전. 설치된 앱의 `versionCode`보다 크면 **업데이트 가능**으로 표시 |
| `summary` | 한 줄 소개 |
| `changelog` | 전체 변경 내역 텍스트 (호환용, 목록이 없으면 줄바꿈 단위로 표시) |
| `changes` | **구조화된 변경 내역 배열** — 아래 참고 |
| `screenshots` | **미리보기 이미지 URL 배열** (선택) — 앱 상세 화면의 가로 갤러리와 웹 스토어 미리보기에 표시. 비어 있거나 없어도 앱은 정상 동작합니다 |
| `apkUrl` | Release 에셋 직링크 (`https://github.com/tjrrb1227-star/MintStore/releases/download/<태그>/<파일>`) |
| `sha256` | APK SHA-256 (소문자 hex) — 앱이 다운로드 후 무결성을 검증하며, 다르면 설치를 막습니다 |
| `sizeBytes` | APK 바이트 크기 |
| `updatedAt` | 이 버전의 배포 날짜 (`YYYY-MM-DD`) |

### `changes` 배열 (구조화된 변경 내역)

민트 스토어의 **업데이트 탭**과 업데이트 가능한 앱 카드에 배지 칩과 함께 바로 표시됩니다. `changelog` 문자열은 호환용으로 계속 둡니다.

| `type` | 화면 라벨 | 색 |
|---|---|---|
| `feature` | ✨ 새 기능 | 에메랄드 |
| `bugfix` | 🐞 버그 수정 | 주황 |
| `improve` | ⚡ 개선 | 보라 |

- `text`는 한 줄 요약으로 씁니다 (카드에서는 최대 2줄, 상세 화면에서는 전문).
- `changes`가 없는 앱은 `changelog`를 줄바꿈(`\n`)으로 나눠 `변경` 라벨로 표시합니다.
- 알 수 없는 `type`은 `개선`으로 처리되고, 빈 `text`는 무시됩니다.

### `screenshots` 배열 (앱 미리보기 이미지)

- 각 앱 전용 미리보기 이미지는 `assets/screenshots/<id>/1.png` ~ `3.png` (**540×960 PNG**)에 두고, `apps.json`에는 그 raw URL을 배열로 넣습니다.
- **민트 스토어 v1.2.0+** 앱 상세 화면에서 미리보기 갤러리(탭하면 전체 화면 확대)로 보여 주고, **v1.2.1+** 에서는 한 장씩 스냅되는 스와이프 캐러셀·페이지 점(`● ○ ○`)과 좌우 스와이프 전체 화면 뷰어로 보여 줍니다. **웹 스토어(index.html)** 에서는 앱 카드 안 가로 스크롤 미리보기(스크롤 스냅 · 클릭하면 라이트박스, 라이트박스는 터치 좌우 스와이프)로 보여 줍니다.
- 개인정보(친구 닉네임·이메일·실제 방 코드 등)가 찍힌 실사용 스크린샷은 절대 올리지 않습니다. 앱 시그니처 컬러에 맞춘 안내 목업만 사용합니다.
- `tools/publish_to_store.py`로 새 버전을 게시해도 기존 `screenshots` 필드는 그대로 보존됩니다.

## 새 버전 올리기 (업데이트 배포)

1. 앱 저장소에서 버전을 올리고 APK를 빌드합니다 (`versionCode`를 반드시 +1).
2. 같은 앱 서명키로 서명된 APK인지 확인합니다 (`versionCode`·`versionName`·서명 인증서).
3. 이 저장소에 Release를 만듭니다:
   - 태그: `<id>-v<versionName>` 예) `lingobattle-v1.2.0`
   - 에셋 파일명: 예) `LingoBattle-v1.2.0.apk`
4. `apps.json`에서 해당 앱 항목의 `versionName`, `versionCode`, `changelog`, `changes`, `apkUrl`, `sha256`, `sizeBytes`, `updatedAt`을 갱신합니다. 새 앱이면 항목을 추가합니다. (미리보기 이미지 URL을 담은 `screenshots` 배열은 버전을 올려도 그대로 두면 됩니다)
5. `apps.json`이 `main`에 올라가는 즉시 민트 스토어 앱(스토어 탭/업데이트 탭)과 웹 페이지에 반영됩니다.
6. 확인: `curl -sIL <apkUrl>` → 302/200, `curl -s https://raw.githubusercontent.com/tjrrb1227-star/MintStore/main/apps.json` → JSON 파싱.

비공개 저장소 `MintStore-App`의 `tools/publish_to_store.py`를 쓰면 3~4번(Release 생성 + 해시 계산 + `apps.json` 갱신 + 검증)을 한 번에 할 수 있습니다.

## 저장소 구조

```
apps.json                    앱 카탈로그 (민트 스토어 앱이 읽는 유일한 데이터)
index.html                   브라우저용 한국어 다운로드 안내 페이지 (apps.json을 읽어 카드 표시)
assets/screenshots/<id>/     앱별 미리보기 이미지 1.png~3.png (540×960)
README.md                    이 문서 (설치 방법·스키마·배포 방법)
```
