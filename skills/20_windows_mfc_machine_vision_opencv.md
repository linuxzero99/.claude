# VS MFC(Dialog) + Machine Vision + OpenCV 스킬 템플릿

## 목표
- MFC Dialog 기반 Windows 앱에서 카메라 캡처 → 비전 처리 → UI 표시를 안정적으로 구현한다.
- UI 멈춤/지연 누적 없이 동작하고, 장시간 운용 시 리소스 누수/스레드 문제를 방지한다.

---

## 스레딩 / UI 규칙 (필수)
- UI thread에서 카메라 캡처(VideoCapture.read) 및 무거운 비전 연산(검출/분할/매칭 등) 금지.
- 캡처/처리는 Worker thread에서 수행한다.
- UI 컨트롤 접근(SetWindowText, Invalidate, GDI 그리기 등)은 UI thread에서만 수행한다.
- UI 갱신은 아래 중 하나로만 한다:
  - SetTimer 기반 폴링(최신 프레임만 가져와 표시)
  - PostMessage(커스텀 메시지)로 “새 프레임 준비됨”을 통지
- 프레임은 큐로 무한 적재하지 않는다. "최신 프레임만 유지" 전략을 기본으로 한다(지연 누적 방지).
- Worker 종료는 atomic flag로 제어하고, OnDestroy/OnCancel에서 반드시 join/정리한다.

---

## 프레임 공유 / 동기화 규칙
- 공유 데이터(최신 프레임 Mat, 결과 구조체)는 mutex로 보호한다.
- 락 구간은 짧게 유지한다(복사/처리는 락 밖에서).
- 기본 전략:
  - Worker: 처리 결과를 latest buffer에 갱신
  - UI: latest를 복사해 표시(표시용 복사 1회는 허용)
- 고성능 필요 시 double-buffer(앞/뒤 버퍼 스왑) 또는 lock-free 최신 포인터 전략을 고려한다.

---

## OpenCV(Mat) 사용 규칙
- clone()/copyTo() 남발 금지: 필요한 지점(스레드 경계, 표시용)에서만 복사한다.
- Mat 수명/소유권을 명확히 한다(임시 Mat 포인터를 UI에 넘기지 않는다).
- 표시 전 BGR → RGB 변환을 수행한다.
- StretchDIBits 사용 시 top-down bitmap(negative height)을 사용한다.
- 해상도는 분리한다:
  - 처리용(process) 해상도: 필요 시 downscale
  - 표시용(view) 해상도: UI 크기에 맞게 scale
- ROI(관심영역) 기반 처리 우선: 전체 프레임 처리 남발 금지.

---

## Machine Vision(산업 비전) 관점 규칙
- 결과는 "수치화"한다: OK/NG, 점수(score), 위치(x,y), 각도(angle), 치수(measure) 등.
- 임계값(threshold)과 파라미터는 하드코딩 금지: 구조체/설정으로 분리하고 기본값을 제공한다.
- 캘리브레이션/픽셀-실측 변환이 필요한 경우:
  - 픽셀 좌표계와 월드 좌표계를 명확히 분리한다.
  - 변환 행렬/스케일은 한 곳에서만 관리한다.
- 조명/노이즈 대응:
  - 전처리(blur/denoise/normalize)를 “선택 가능”하게 구성한다.
  - 자동 노출/화이트밸런스 등 카메라 설정은 가능하면 고정 또는 사용자 설정으로 노출한다.

---

## 오버레이/표시 규칙
- Worker에서 “표시 이미지에 직접 그리기”를 기본으로 하지 않는다.
- 권장: 처리 결과(도형/텍스트/좌표 리스트)를 별도 구조체로 만들고 UI thread에서 오버레이를 그린다.
- 표시는 다음 중 하나를 사용:
  - StretchDIBits 기반 CStatic/Picture Control 렌더링(권장)
  - 필요 시 GDI+ / Direct2D는 선택(성능/개발비 고려)
- 표시가 목적이 아니라면, 처리 파이프라인과 표시 파이프라인을 분리한다.

---

## 에러 처리 / 안정성 (필수)
- 카메라 open 실패/프레임 read 실패는 반드시 처리한다:
  - 장치 인덱스, 권한, 타 앱 점유, 해상도/포맷 불일치 가능성을 안내한다.
- 예외/오류 시에도 리소스가 정리되도록 RAII를 우선한다.
- 종료 시나리오를 항상 포함한다:
  - Stop 버튼
  - 창 닫기(OnDestroy/OnCancel)
  - 장치 분리/재연결 가능성(옵션)

---

## 성능 기준(권장)
- UI는 30fps 목표(필요 시 15fps로 낮춰도 UI 멈춤 없게).
- 처리 시간이 프레임 간격을 초과하면 프레임 드롭을 허용한다(지연 누적 금지).
- 디버그 로그/시각화는 릴리즈 성능을 해치지 않게 플래그로 제어한다.

---

## 코드 품질 규칙
- 클래스 책임 분리:
  - Capture(카메라), Vision(처리), View(UI)로 분리한다.
- 헤더 의존성 최소화: OpenCV 헤더 포함은 구현(.cpp)로 밀어 넣는 것을 우선한다.
- 전역 변수 사용 금지(필요 시 singleton보다 DI/멤버 구성 선호).
- 매직넘버 금지: 상수/설정 구조체로 분리한다.

---

## 폼, 컨트롤 디자인
- 폼 생성은 main class 를 참조한다.
- 폼 Background color = datk gray
- Button 은 CButtonTS class 이용한다.
  - Background color = dark gray
  - Forground color = white

---

## 파일 쓰기 또는 생성 규칙
- .cpp, .h 
  - 파일 신규 작성, 수정 탐색 시 인코딩은 UTF-8 BOM 로 저장
- .rc 파일
  - 리소스 파일 신규 작성, 수정, 탐색 시 인코딩은 ANSI 로 저장