> 안드로이드 API : https://minwook-shin.github.io/capstone-2024-03-web/adb_api/

> 이미지 처리 API : https://minwook-shin.github.io/capstone-2024-03-web/image_api/

> 변수 매니저 API : https://minwook-shin.github.io/capstone-2024-03-web/vm_api/

> 위 사이트는 수동 입력이 아니므로 더욱 더 정확한 내용으로 구성되어 있습니다.

# ADB API Specification

## scroll up Operator

<summary><code>POST</code> <code><b>/scroll_up</b></code> </summary>

### Parameters

| name   | data type | description   |
|--------|-----------|---------------|
| task_id| json      | 고유한 작업 아이디 |
| time   | json      | 작업 횟수       |

## scroll down Operator

<summary><code>POST</code> <code><b>/scroll_down</b></code> </summary>

### Parameters

| name   | data type | description   |
|--------|-----------|---------------|
| task_id| json      | 고유한 작업 아이디 |
| time   | json      | 작업 횟수       |

## Single Click Operator

<summary><code>POST</code> <code><b>/single_click </b></code> </summary>

### Parameters

| name   | data type | description   |
|--------|-----------|---------------|
| task_id| json      | 고유한 작업 아이디 |
| time   | json      | 작업 횟수       |
| x     | json      | 터치 X 좌표      |
| y     | json      | 터치 Y 좌표      |

## Long press Operator

<summary><code>POST</code> <code><b>/long_press </b></code> </summary>

### Parameters

| name   | data type | description   |
|--------|-----------|---------------|
| task_id| json      | 고유한 작업 아이디 |
| time   | json      | 작업 횟수       |
| x     | json      | 터치 X 좌표      |
| y     | json      | 터치 Y 좌표      |



## Short cut Operator

<summary><code>POST</code> <code><b>/short_cut </b></code> </summary>

### Parameters

| name   | data type | description   |
|--------|-----------|---------------|
| task_id| json      | 고유한 작업 아이디 |
| time   | json      | 작업 횟수       |
| key_event | json      | 사전 정의된 키 이벤트 |

## Iteration Operator

<summary><code>POST</code> <code><b>/iteration </b></code> </summary>

### Parameters

| name   | data type | description   |
|--------|-----------|---------------|
| task_id| json      | 고유한 작업 아이디 |
| time   | json      | 작업 횟수       |
| functions | json      | 함수 정의 리스트 |

## Delay Operator

<summary><code>POST</code> <code><b>/delay </b></code> </summary>

### Parameters

| name   | data type | description   |
|--------|-----------|---------------|
| task_id| json      | 고유한 작업 아이디 |
| time   | json      | 기다리는 시간      |

## Text input Operator

<summary><code>POST</code> <code><b>/input_text </b></code> </summary>

### Parameters

| name   | data type | description   |
|--------|-----------|---------------|
| task_id| json      | 고유한 작업 아이디 |
| input_text | json  | 입력 문구    |
| time   | json      | 작업 횟수     |

<summary><code>GET</code> <code><b>/install_keyboard </b></code> </summary>

### Parameters

None

<summary><code>GET</code> <code><b>/reset_keyboard </b></code> </summary>

### Parameters

None

<summary><code>GET</code> <code><b>/check_keyboard </b></code> </summary>

### Parameters

None

## Screen Capture

<summary><code>GET</code> <code><b>/screen</b></code> </summary>

### Parameters

None

<summary><code>GET</code> <code><b>/screen/download </b></code> </summary>

### Parameters

None

<summary><code>POST</code> <code><b>/screen_capture </b></code> </summary>

### Parameters

| name   | data type | description   |
|--------|-----------|---------------|
| task_id| json      | 고유한 작업 아이디 |
| time   | json      | 작업 횟수     |

## Run Tasks

<summary><code>GET</code> <code><b>/run</b></code> </summary>

### Parameters

None


## Clear Tasks

<summary><code>DELETE</code> <code><b>/clear</b></code></summary>

### Parameters

None

## Get Tasks

<summary><code>GET</code> <code><b>/tasks</b></code> </summary>

### Parameters

None


# Image API Specification

## Template matching

<summary><code>POST</code> <code><b>/template_matching </b></code> </summary>

### Parameters

| name   | data type | description   |
|--------|-----------|---------------|
| image | blob      | 안드로이드 화면 |
| template   | blob      | 매칭할 이미지       |


## extract texts

<summary><code>POST</code> <code><b>/extract_texts </b></code> </summary>

### Parameters

| name   | data type | description   |
|--------|-----------|---------------|
| image | blob      | 안드로이드 화면 |
| top_left_x   | int      | 좌측 상단 X 축 좌표 |
| top_left_y   | int      | 좌측 상단 y 축 좌표 |
| bottom_right_x   | int      | 우측 하단 X 축 좌표 |
| bottom_right__y   | int      | 우측 하단 y 축 좌표 |


