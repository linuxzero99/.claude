# Vision Dev Skill

이 프로젝트는 **MFC 기반 Windows 다이얼로그 애플리케이션 + OpenCV/Matrox 비전 시스템** 통합 개발 환경이다.
아래 규칙을 항상 준수하여 코드를 작성·수정한다.

---

## 파일 인코딩 규칙

- `.cpp` / `.h` → **UTF-8 BOM** (`\xEF\xBB\xBF` 시그니처 포함)
- `.rc` (리소스 파일) → **ANSI** (CP949 / EUC-KR)
- 새 파일 생성 시 인코딩을 명시적으로 지정한다

---

## 문자열 처리 규칙

- 문자열 리터럴은 `_T("...")` 매크로 사용 (Unicode/Multibyte 공용)
- `char*` ↔ `wchar_t*` 변환 시 `StringConvert.h` 유틸리티 활용
- `CString` 사용 권장 (MFC 문자열 타입)
- OpenCV `cv::Mat` → MFC 표시 시 BGR→RGB 변환 후 `CBitmap` 또는 `ImgViewLib` 사용

---

## MFC 다이얼로그 개발 패턴

### 새 다이얼로그 추가
1. `.rc` 파일(ANSI)에 `IDD_` 리소스 추가
2. `resource.h`에 ID 정의
3. `CDialog` 파생 클래스 생성 (`~Dlg.h` / `~Dlg.cpp`, UTF-8 BOM)
4. `StdAfx.h` include 필수

### 클래스 명명
- 클래스 접두사 `C` (MFC 관례): `CMyFeatureDlg`
- 파일명: `MyFeatureDlg.h` / `MyFeatureDlg.cpp`
- 멤버 변수 접두사: `m_`

### 메시지 처리
```cpp
// WM_APP 기반 커스텀 메시지 (StdAfx.h 참조)
// WM_MSG_STATUS = WM_APP + 200
// WM_MSG_LOG    = WM_APP + 300
afx_msg LRESULT OnMsgStatus(WPARAM wParam, LPARAM lParam);
```

### 스레드 안전 UI 업데이트
```cpp
// 워커 스레드에서 UI 업데이트 시 PostMessage 사용
GetParent()->PostMessage(WM_MSG_STATUS, _MSG_INSPECTING_, 0);
```

---

## OpenCV 이미지 처리 패턴

### 기본 Mat 사용
```cpp
#include <opencv2/opencv.hpp>

cv::Mat img = cv::imread("path", cv::IMREAD_GRAYSCALE);
if (img.empty()) { /* 오류 처리 */ return; }

// 이진화
cv::Mat binary;
cv::threshold(img, binary, 128, 255, cv::THRESH_OTSU);
```

### MFC 다이얼로그에 OpenCV 이미지 표시
```cpp
// cv::Mat → HBITMAP 변환 후 CStatic/Picture Control에 표시
void DisplayMatToControl(cv::Mat& mat, CStatic* pCtrl)
{
    cv::Mat rgb;
    cv::cvtColor(mat, rgb, cv::COLOR_BGR2RGB);
    // ImgViewLib의 CImgView 컨트롤 활용 권장
}
```

### ROI 처리
```cpp
// CPolygon / CMultiPolygon (ImageProcessLib) 으로 다각형 ROI 마스크 생성
// 직사각형 ROI
cv::Rect roi(x, y, width, height);
cv::Mat roiMat = img(roi);
```

---

## 비전 시스템 (Matrox MIL + 라인스캔)

### 카메라 구성
- 헤드당 카메라 2대: 라인스캔(`GRAB_LINE_SCAN_CAMERA`) + 에어리어(`GRAB_AREA_CAMERA`)
- `NumOfHead` = 3, `NumOfCameraPerHead` = 2 (`define.h` 참조)
- 카메라 제어: `CMilLib` (`MilLib.cpp/.h`) 래퍼 사용

### 이미지 취득 흐름
```
PLC 트리거 신호 → CCtrlIObyMelSec → CEQOPCtrl → CMilLib::Grab()
→ CGlassInspection::Inspect() → 결함 판정 → PostMessage(서버)
```


---

## 소켓 통신 (서버 ↔ 클라이언트)

- 서버: `CMainSocket` (`MainSocket.cpp/.h`)
- 클라이언트: `CClientSock` (`ClientSock.cpp/.h`)
- 커맨드 파싱: `CParseCommand` (`ParseCommand.cpp/.h`)
- 통신 프로토콜은 `ParseCommand.h`의 명령어 정의 참조

---

## PLC I/O 제어

```cpp
// MELSEC PLC I/O 읽기/쓰기
CCtrlIObyMelSec* pIO = &g_CtrlIO;  // Extern.h 전역 참조
pIO->SetBitDevice(addr, value);     // 출력
pIO->GetBitDevice(addr, &value);    // 입력
```

---

## 로깅

```cpp
// LogFile DLL 사용

```

