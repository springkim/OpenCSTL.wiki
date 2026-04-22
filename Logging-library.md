<a href="https://github.com/springkim/OpenCSTL/wiki"><img src="https://img.shields.io/badge/OpenCSTL-17181e?style=for-the-badge&logo=c&logoColor=white"></a><a href="https://github.com/springkim/OpenCSTL/wiki/OpenCSTL-reference"><img src="https://img.shields.io/badge/Logging_library-1c2537?style=for-the-badge"></a>
 



OpenCSTL은 크로스플랫폼 CLI 컬러 출력 및 메세지 박스와 GUI 메세지 박스로  **로그 레벨 6단계**의 로깅 라이브러리롸 두 종류의 MsgBoxCLI와 MsbBoxGUI를 제공합니다. 모든 로그 함수는 `printf`와 동일한 `(const char *format, ...)` 시그니처를 따르며, 전역 `LOGGING logging` 구조체를 통해 함수 포인터로 노출됩니다. Windows에서는 `ENABLE_VIRTUAL_TERMINAL_PROCESSING`을 시도한 뒤 실패하면 `SetConsoleTextAttribute`로 폴백하고, Linux/macOS에서는 ANSI escape sequence를 그대로 사용합니다.
 
<img width="421" height="218" alt="WindowsTerminal_suTDJagAPu" src="https://github.com/user-attachments/assets/4834ada3-ac00-49f6-926f-225622d53138" />

---
 
## 1. Log Levels
 
### 1.1 `logging.debug` — Debug message
 
`OCSTL_DEBUG`가 정의된 빌드(즉, `_DEBUG` 정의 또는 `NDEBUG` 미정의)에서만 초록색으로 메시지를 출력합니다. Release 빌드에서는 호출이 `return 0;`으로 축약되어 런타임 비용이 사실상 없습니다.
 
- **Color**: Green 🟩
- **Build**: Debug 전용
- **Use case**: 개발 중 추적 정보, 메모리 할당/해제 로그, 내부 상태 덤프
```c
logging.debug("opencstl tracer init");
logging.debug("%p: %s, %s, %d", ptr, file, func, line);
```
 
### 1.2 `logging.info` — Information
 
일반적인 정보성 메시지를 파란색으로 출력합니다. 빌드 모드와 관계없이 항상 활성화됩니다.
 
- **Color**: Blue 🟦
- **Build**: 항상 활성
- **Use case**: 시작/종료 메시지, 진행 상황, 설정 요약
```c
logging.info("OpenCSTL %s on %s", opencstl_version, OCSTL_OS_STR);
logging.info("Loaded %zu items in %.2fms", count, elapsed_ms);
```
 
### 1.3 `logging.warning` — Warning
 
복구 가능한 이상 상황을 노란색으로 출력합니다. 프로그램은 계속 실행됩니다.
 
- **Color**: Yellow 🟨
- **Build**: 항상 활성
- **Use case**: 누수된 리소스, 사용자가 주의해야 할 상태, deprecated API 호출
```c
logging.warning("%d memory blocks were not released", zalloc_size);
logging.warning("config file not found, using defaults");
```
 
### 1.4 `logging.error` — Error
 
복구 가능하지만 즉시 조치가 필요한 오류를 빨간색으로 출력합니다. `assert` 실패 등 내부 검증 실패 시에도 사용됩니다.
 
- **Color**: Red 🟥
- **Build**: 항상 활성
- **Use case**: 파일 열기 실패, API 호출 실패, 검증 실패
```c
logging.error("Verification failed: %s, file %s, line %d", expr, file, line);
logging.error("failed to open '%s': %s", path, strerror(errno));
```
 
### 1.5 `logging.critical` — Critical
 
시스템 전체에 영향을 미치는 심각한 오류를 마젠타색으로 출력합니다. `error`보다 한 단계 위 심각도로, 서비스 중단 직전 상태를 나타냅니다.
 
- **Color**: Magenta 🟪
- **Build**: 항상 활성
- **Use case**: 데이터 무결성 위반, 복구 불가능한 오류지만 프로세스는 유지 가능한 경우
```c
logging.critical("database checksum mismatch at block %lu", block_id);
logging.critical("worker thread #%d crashed, restarting", tid);
```
 
### 1.6 `logging.fatal` — Fatal error
 
abort 함수의 Generic 버전입니다. 메시지를 포맷한 뒤 OS 네이티브 GUI 대화상자로 표시하고 선택한 버튼에 따라 종료,무시,다시시작 줄 하나를 실행합니다. 

- **Color**: Cyan ⬜
- **Build**: 항상 활성
- **Use case**: 복구 불가능한 초기화 실패, assertion 위반, out-of-memory
```c
if (!g_context) {
    logging.fatal("failed to initialize context: %s", reason);
}
```
 
## 2. Message Box library


> [!IMPORTANT]  
> Linux의 경우에는 `sudo apt install zenity -y`로 zenity를 설치해야 GUI 메세지 박스를 사용할 수 있습니다.

<p align="center">
    <img height="258" alt="msgbox_linux" src="https://github.com/user-attachments/assets/605c4a4c-d04d-48fe-b186-8e344ce662db" />
    <img width="413" height="258" alt="msgboc_windows" src="https://github.com/user-attachments/assets/5d617a4e-9793-427a-89ee-b42e92086048" />
</p>
 



---
 
## 3. Color Scheme
 
로그 레벨별 색상은 ANSI escape sequence로 정의되어 있으며, Windows에서는 `ansi_to_winattr()`을 통해 `WORD` 속성으로 매핑됩니다.
 
| Level | ANSI | Escape | Windows Attribute |
|---|---|---|---|
| debug | Green | `\033[32m` | `FOREGROUND_GREEN \| FOREGROUND_INTENSITY` |
| info | Blue | `\033[34m` | `FOREGROUND_BLUE \| FOREGROUND_INTENSITY` |
| warning | Yellow | `\033[33m` | `FOREGROUND_RED \| FOREGROUND_GREEN \| FOREGROUND_INTENSITY` |
| error | Red | `\033[31m` | `FOREGROUND_RED \| FOREGROUND_INTENSITY` |
| critical | Magenta | `\033[35m` | `FOREGROUND_RED \| FOREGROUND_BLUE \| FOREGROUND_INTENSITY` |
| fatal | Cyan | `\033[36m` |  ` FOREGROUND_GREEN \| FOREGROUND_BLUE \| FOREGROUND_INTENSITY`|`
 
출력 후에는 `\033[0m`으로 색상을 자동 리셋하므로 이후의 `printf` 출력은 터미널 기본 색상으로 돌아갑니다.
 

 
---
 
## 4. Return Value
 
모든 로그 함수는 내부적으로 `vprintf`의 반환값을 그대로 돌려줍니다.
 
- **성공**: 출력된 문자 수 (음수가 아님)
- **실패**: 음수 값 (stdio 오류)
- **`debug` (Release)**: 항상 `0`
반환값 검사가 필요한 경우는 드물지만, 파이프가 닫힌 환경(`head`, `less` 등)에서 출력 실패를 감지할 때 활용할 수 있습니다.
 
---
 
## 5. Example
 
```c
#include "opencstl.h"


int main() {
    MsgBoxCLI("Logging library: %s", opencstl_version());

    logging.debug("debug logging message");
    logging.info("info logging message");
    logging.warning("warning logging message");
    logging.error("error logging message");
    logging.critical("critical logging message");
    logging.fatal("fatal logging message");

    MsgBoxGUI("%d / 0  - divide by zero", 777);
}

```
 

 
---
 
## 6. Notes
 
- 모든 함수는 자동으로 개행(`\n`)을 추가하므로 `format`에 `\n`을 중복해서 넣을 필요가 없습니다.
- Thread-safety는 보장되지 않습니다. 멀티스레드 환경에서는 호출 지점에서 뮤텍스로 직렬화하거나 커스텀 핸들러로 교체하세요.
- `fatal`의 메시지 버퍼는 내부 `static char buf[1024]`를 사용하므로 1024바이트를 초과하는 메시지는 잘립니다.