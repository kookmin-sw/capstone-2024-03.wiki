# API Specification

> 03.19 기준 다중 반복 오퍼레이터까지 구현한 상태의 문서입니다.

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


## Short cut Operator

<summary><code>POST</code> <code><b>/short_cut </b></code> </summary>

### Parameters

| name   | data type | description   |
|--------|-----------|---------------|
| task_id| json      | 고유한 작업 아이디 |
| time   | json      | 작업 횟수       |
| key_event | json      | 사전 정의된 키 이벤트 |

## Short cut Operator

<summary><code>POST</code> <code><b>/short_cut </b></code> </summary>

### Parameters

| name   | data type | description   |
|--------|-----------|---------------|
| task_id| json      | 고유한 작업 아이디 |
| time   | json      | 작업 횟수       |
| key_event | json      | 사전 정의된 키 이벤트 |

## Delay Operator

<summary><code>POST</code> <code><b>/delay </b></code> </summary>

### Parameters

| name   | data type | description   |
|--------|-----------|---------------|
| task_id| json      | 고유한 작업 아이디 |
| time   | json      | 기다리는 시간      |
  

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

