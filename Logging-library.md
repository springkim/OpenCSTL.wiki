<a href="https://github.com/springkim/OpenCSTL/wiki"><img src="https://img.shields.io/badge/OpenCSTL-17181e?style=for-the-badge&logo=c&logoColor=white"></a><a href="https://github.com/springkim/OpenCSTL/wiki/OpenCSTL-reference"><img src="https://img.shields.io/badge/Logging_library-1c2537?style=for-the-badge"></a>
 
OpenCSTL은 크로스플랫폼 ANSI 컬러 출력과 GUI 대화상자를 통합한 **로그 레벨 6단계**의 로깅 라이브러리를 제공합니다. 모든 로그 함수는 `printf`와 동일한 `(const char *format, ...)` 시그니처를 따르며, 전역 `LOGGING logging` 구조체를 통해 함수 포인터로 노출됩니다. Windows에서는 `ENABLE_VIRTUAL_TERMINAL_PROCESSING`을 시도한 뒤 실패하면 `SetConsoleTextAttribute`로 폴백하고, Linux/macOS에서는 ANSI escape sequence를 그대로 사용합니다.
 
* **logging.debug**: 디버그 메시지 (초록)
* **logging.info**: 일반 정보 (파랑)
* **logging.warning**: 경고 (노랑)
* **logging.error**: 오류 (빨강)
* **logging.critical**: 치명적 상황 (마젠타)
* **logging.fatal**: 프로세스 즉시 종료 + GUI 대화상자
---
 
## 1. Log Levels
 
### 1.1 `logging.debug` — Debug message
 
`OCSTL_DEBUG`가 정의된 빌드(즉, `_DEBUG` 정의 또는 `NDEBUG` 미정의)에서만 초록색으로 메시지를 출력합니다. Release 빌드에서는 호출이 `return 0;`으로 축약되어 런타임 비용이 사실상 없습니다.
 
- **Color**: Green (`\033[32m`)
- **Build**: Debug 전용 (Release에서는 no-op)
- **Use case**: 개발 중 추적 정보, 메모리 할당/해제 로그, 내부 상태 덤프
```c
logging.debug("opencstl tracer init");
logging.debug("%p: %s, %s, %d", ptr, file, func, line);
```
 
### 1.2 `logging.info` — Information
 
일반적인 정보성 메시지를 파란색으로 출력합니다. 빌드 모드와 관계없이 항상 활성화됩니다.
 
- **Color**: Blue (`\033[34m`)
- **Build**: 항상 활성
- **Use case**: 시작/종료 메시지, 진행 상황, 설정 요약
```c
logging.info("OpenCSTL %s on %s", opencstl_version, OCSTL_OS_STR);
logging.info("Loaded %zu items in %.2fms", count, elapsed_ms);
```
 
### 1.3 `logging.warning` — Warning
 
복구 가능한 이상 상황을 노란색으로 출력합니다. 프로그램은 계속 실행됩니다.
 
- **Color**: Yellow (`\033[33m`)
- **Build**: 항상 활성
- **Use case**: 누수된 리소스, 사용자가 주의해야 할 상태, deprecated API 호출
```c
logging.warning("%d memory blocks were not released", zalloc_size);
logging.warning("config file not found, using defaults");
```
 
### 1.4 `logging.error` — Error
 
복구 가능하지만 즉시 조치가 필요한 오류를 빨간색으로 출력합니다. `assert` 실패 등 내부 검증 실패 시에도 사용됩니다.
 
- **Color**: Red (`\033[31m`)
- **Build**: 항상 활성
- **Use case**: 파일 열기 실패, API 호출 실패, 검증 실패
```c
logging.error("Verification failed: %s, file %s, line %d", expr, file, line);
logging.error("failed to open '%s': %s", path, strerror(errno));
```
 
### 1.5 `logging.critical` — Critical
 
시스템 전체에 영향을 미치는 심각한 오류를 마젠타색으로 출력합니다. `error`보다 한 단계 위 심각도로, 서비스 중단 직전 상태를 나타냅니다.
 
- **Color**: Magenta (`\033[35m`)
- **Build**: 항상 활성
- **Use case**: 데이터 무결성 위반, 복구 불가능한 오류지만 프로세스는 유지 가능한 경우
```c
logging.critical("database checksum mismatch at block %lu", block_id);
logging.critical("worker thread #%d crashed, restarting", tid);
```
 
### 1.6 `logging.fatal` — Fatal error
 
프로세스를 **즉시 종료**합니다. 메시지를 포맷한 뒤 OS 네이티브 GUI 대화상자로 표시하고 `exit(EXIT_FAILURE)`를 호출합니다. 반환되지 않으므로 뒤 이어오는 코드는 실행되지 않습니다.
 
- **Behavior**: GUI 대화상자 → `exit(EXIT_FAILURE)`
- **Build**: 항상 활성
- **Use case**: 복구 불가능한 초기화 실패, assertion 위반, out-of-memory
```c
if (!g_context) {
    logging.fatal("failed to initialize context: %s", reason);
    // 여기에 도달하지 않음
}
```
 
플랫폼별 대화상자 구현:
 
| OS / Compiler | 구현 |
|---|---|
| Windows (MSVC/Clang/GCC) | `MessageBoxA(NULL, msg, "FATAL", MB_OK \| MB_ICONERROR)` |
| Windows (TCC) | GUI 없음, `stderr`로 `[FATAL] %s\n` 출력 |
| Windows (NVCC) | GUI 없음, `stderr`로 `[FATAL] %s\n` 출력 |
| macOS | `osascript -e 'display dialog ... with icon stop'` |
| Linux | `zenity \|\| kdialog`, 둘 다 없으면 `stderr` 폴백 |
 
---
 
## 2. LOGGING Structure
 
로깅 API는 전역 구조체 인스턴스 `logging`을 통해 접근합니다. 함수 포인터 기반이므로 런타임에 교체가 가능합니다.
 
```c
typedef int (*logging_fn)(const char *format, ...);
 
typedef struct LOGGING {
    logging_fn debug;
    logging_fn info;
    logging_fn warning;
    logging_fn error;
    logging_fn critical;
    logging_fn fatal;
} LOGGING;
 
static LOGGING logging = {
    _logging_debug,
    _logging_info,
    _logging_warning,
    _logging_error,
    _logging_critical,
    _logging_fatal,
};
```
 
### Custom handler 주입
 
테스트나 파일 로깅용 커스텀 핸들러로 교체할 수 있습니다.
 
```c
static int silent_debug(const char *fmt, ...) {
    // 디버그 출력 비활성화
    return 0;
}
 
static int file_error(const char *fmt, ...) {
    va_list args;
    va_start(args, fmt);
    int ret = vfprintf(log_fp, fmt, args);
    fputc('\n', log_fp);
    va_end(args);
    return ret;
}
 
int main(void) {
    logging.debug = silent_debug;
    logging.error = file_error;
    // ...
}
```
 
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
| fatal | — | — | (GUI dialog 사용) |
 
출력 후에는 `\033[0m`으로 색상을 자동 리셋하므로 이후의 `printf` 출력은 터미널 기본 색상으로 돌아갑니다.
 
---
 
## 4. Windows Terminal Handling
 
Windows는 두 가지 경로를 순차적으로 시도합니다.
 
1. **VT100 활성화 시도**: `GetStdHandle(STD_OUTPUT_HANDLE)`에 `ENABLE_VIRTUAL_TERMINAL_PROCESSING` 플래그를 `SetConsoleMode`로 설정합니다. Windows 10 1511 이상 / Windows 11 / Windows Terminal에서 성공합니다.
2. **레거시 콘솔 폴백**: VT100 활성화에 실패하면 `SetConsoleTextAttribute`로 색상을 변경하고, 출력 후 흰색(`FOREGROUND_RED | FOREGROUND_GREEN | FOREGROUND_BLUE`)으로 복원합니다.
상태는 `static int s_ansi_enabled` 캐시에 저장되어 프로세스 전체에서 한 번만 검사됩니다.
 
```c
static int try_enable_ansi(void) {
    if (s_ansi_enabled == -1) {
        HANDLE h = GetStdHandle(STD_OUTPUT_HANDLE);
        DWORD mode = 0;
        if (!GetConsoleMode(h, &mode)) {
            s_ansi_enabled = 0;
        } else {
            s_ansi_enabled = SetConsoleMode(h, mode | ENABLE_VIRTUAL_TERMINAL_PROCESSING) ? 1 : 0;
        }
    }
    return s_ansi_enabled;
}
```
 
---
 
## 5. Return Value
 
`fatal`을 제외한 모든 로그 함수는 내부적으로 `vprintf`의 반환값을 그대로 돌려줍니다.
 
- **성공**: 출력된 문자 수 (음수가 아님)
- **실패**: 음수 값 (stdio 오류)
- **`debug` (Release)**: 항상 `0`
- **`fatal`**: 반환되지 않음 (프로세스 종료)
반환값 검사가 필요한 경우는 드물지만, 파이프가 닫힌 환경(`head`, `less` 등)에서 출력 실패를 감지할 때 활용할 수 있습니다.
 
---
 
## 6. Example
 
```c
#include "opencstl.h"
 
int main(void) {
    logging.debug("starting up with pid=%d", getpid());       // Debug 빌드에서만
    logging.info("OpenCSTL %s", opencstl_version);
    logging.warning("config.json not found, using defaults");
 
    FILE *fp = fopen("data.bin", "rb");
    if (!fp) {
        logging.error("open failed: %s", strerror(errno));
        return 1;
    }
 
    if (!validate_header(fp)) {
        logging.critical("corrupted header detected");
        fclose(fp);
        return 2;
    }
 
    void *ctx = init_context();
    if (!ctx) {
        logging.fatal("cannot allocate context");  // GUI 대화상자 + exit(1)
    }
 
    // ...
    fclose(fp);
    return 0;
}
```
 
**출력 (Debug 빌드, Windows Terminal 기준)**
 
```
starting up with pid=12345     ← 초록
OpenCSTL 0.9.0                 ← 파랑
config.json not found, ...     ← 노랑
```
 
---
 
## 7. Notes
 
- 모든 함수는 자동으로 개행(`\n`)을 추가하므로 `format`에 `\n`을 중복해서 넣을 필요가 없습니다.
- Thread-safety는 보장되지 않습니다. 멀티스레드 환경에서는 호출 지점에서 뮤텍스로 직렬화하거나 커스텀 핸들러로 교체하세요.
- `fatal`의 메시지 버퍼는 내부 `static char buf[1024]`를 사용하므로 1024바이트를 초과하는 메시지는 잘립니다.
- NVCC로 컴파일되는 CUDA 코드에서는 `__fatal_message_box`가 `fprintf(stderr, ...)`로 축약되어 GUI가 뜨지 않습니다.
- Linux 헤드리스 환경에서는 `zenity`/`kdialog` 부재 시 자동으로 stderr 폴백이 동작합니다.