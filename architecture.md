> 해당 내용은 https://minwook-shin.github.io/capstone-2024-03-web/docs/internals/architecture/ 에서 관리됩니다.

# Architecture

* 최신

![capstone_2024_03 drawio](https://github.com/kookmin-sw/capstone-2024-03/assets/12551635/bf07fd75-5092-4cb8-94d5-3bb4038fb0fd)



* 중간 발표 이전
Client - ADB API [scheduler] - Phone 

![capstone_2024_03 drawio](https://github.com/kookmin-sw/capstone-2024-03/assets/12551635/5c7af0bd-e9f1-4203-836e-6a734b129133)

## used (hand-made) third-party package

![capstone_sub_package_uml drawio](https://github.com/kookmin-sw/capstone-2024-03/assets/12551635/c57a2e77-31f4-4a8c-9265-351c7aeba689)

![capstone_sub_package_part_2_uml drawio](https://github.com/kookmin-sw/capstone-2024-03/assets/12551635/0d24d9c4-e943-4fc7-a123-629cd98d9b81)



## used (hand-made) third-party Logger package

![capstone_logger_uml drawio](https://github.com/kookmin-sw/capstone-2024-03/assets/12551635/4db3bdf4-4cf0-45aa-bd90-163456a70c97)

![image](https://github.com/kookmin-sw/capstone-2024-03/assets/12551635/a22be2b9-ef47-48cb-acbe-f2e83230d5f3)

## Client

```
App
│
├── TaskList
│
├── FlowList
│   ├── OptionInput
│   └── IterationControl
│
├── ControlButtons
│
└── ScreenViewer
```