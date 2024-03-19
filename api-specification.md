# API Specification

> 03.12 기준 스크롤 기능만 구현한 상태의 문서입니다.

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
  

## Screen Capture

<summary><code>GET</code> <code><b>/screen</b></code> </summary>

### Parameters

None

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

