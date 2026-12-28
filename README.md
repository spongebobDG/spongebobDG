# 김대건

로봇 소프트웨어 개발자입니다. 로봇을 직접 조립하고 배선해 움직여 보고, 문제가 생기면 소프트웨어부터 배선까지 차례로 확인해 원인을 찾습니다.

> Robot software engineer building and debugging real hardware: ROS 2 mobile robots, vision-guided arms, and ESP32 devices.

| [TurtleBot Fleet Ops](https://github.com/spongebobDG/turtlebot-fleet-ops) | [Dobot Vision Sorter](https://github.com/spongebobDG/dobot-vision-sorter) |
|---|---|
| <img src="https://raw.githubusercontent.com/spongebobDG/turtlebot-fleet-ops/main/screenshot/demo-goal.gif" alt="목적지로 이동하는 TurtleBot3와 웹 관제 지도" width="250"> | <img src="https://raw.githubusercontent.com/spongebobDG/dobot-vision-sorter/main/assets/demo.gif" alt="블록을 집어 분류함에 옮기는 Dobot" width="250"> |
| 웹에서 지정한 목적지로 이동하는 TurtleBot3 | 카메라로 블록을 구분해 옮기는 로봇 팔 |

| [Camping Safe Guard](https://github.com/spongebobDG/Camping-Safe-Guard) | [ROS 2 Custom AGV](https://github.com/spongebobDG/ros2-custom-agv) |
|---|---|
| <img src="https://raw.githubusercontent.com/spongebobDG/Camping-Safe-Guard/main/docs/images/demo.gif" alt="가스 농도에 따라 경보가 바뀌는 시연" width="250"> | <img src="https://raw.githubusercontent.com/spongebobDG/ros2-custom-agv/main/docs/media/agv-demo.gif" alt="직접 제작한 AGV의 실내 주행" width="250"> |
| 일산화탄소를 감지해 웨어러블로 알리는 장치 | 직접 제작한 2륜 AGV의 실기 주행 |

## 프로젝트

| 프로젝트 | 구성 | 주요 결과 |
|---|---|---|
| [TurtleBot Fleet Ops](https://github.com/spongebobDG/turtlebot-fleet-ops) | 개인, 부트캠프 우수상 | 통신 단절 후 **0.301–0.305초** 안에 정지, **600초 순찰 11바퀴** 오류 0건 |
| [Camping Safe Guard](https://github.com/spongebobDG/Camping-Safe-Guard) | 4인 팀장, KCC 2026 제1저자 | 모델 **174.2KB → 18.8KB**, 실기기에서 단계별 경보 시연 |
| [Dobot Vision Sorter](https://github.com/spongebobDG/dobot-vision-sorter) | 개인 | 직접 만든 데이터셋으로 학습, 실기기 선별 **64.7초** |
| [ROS 2 Custom AGV](https://github.com/spongebobDG/ros2-custom-agv) | 차량 직접 제작 | EKF 센서 융합, SLAM, Nav2 연결, 실기 주행 영상 |
| [Robot Arm Vision](https://github.com/spongebobDG/aip_robotarm_vision) | 개인 | 4축 조그 **5분 18초** 동안 1초 이상 통신 끊김 0건 |
| [AIP Swarm](https://github.com/spongebobDG/aip-swarm-portfolio) | 5인 팀 | 웹 관제·카메라·서브 차량 담당, 3대 동시 구동은 무선 통신 지연으로 실패 |
| [sLLM Mission Gate](https://github.com/spongebobDG/sllm-mission-gate) | 개인, 시뮬레이션(SITL) | 문장 명령을 sLLM이 임무로 변환, 코드 검사와 사람 승인 후 왕복 비행 |
| [RobotOps Dashboard](https://github.com/spongebobDG/ros2-robotops-dashboard) | 개인, 모의 데이터 | 장애 로그 진단과 MLflow·Grafana 운영 구성, 테스트 46개 |

팀 프로젝트에서 제가 맡은 부분은 [AIP Swarm 기여 정리](https://github.com/spongebobDG/aip-swarm-case-study)와 각 저장소의 README에 구분해 두었습니다.

## 직접 한 일

- **하드웨어 제작**: AGV, 로봇 팔, 가스 감지 장치의 조립과 배선, 3D 프린팅 케이스 제작
- **데이터와 모델**: 블록 사진 촬영과 라벨링, YOLOv8 분할 모델과 1D-CNN 학습
- **원인 추적**: LiDAR 데이터가 안 들어오는 문제를 토픽부터 배선까지 9단계로 확인해 [빠진 TX 선을 발견](https://github.com/spongebobDG/turtlebot-fleet-ops/blob/main/docs/case-studies/lds02-scan-data-recovery.md)
- **실기기 시험**: 통신을 일부러 끊어 정지 시간을 측정하고, 순찰과 구동을 반복 시험

## 사용 기술

| 분야 | 내용 |
|---|---|
| 로봇 | ROS 2 Humble, Nav2, SLAM Toolbox, AMCL, TF2 |
| 언어 | Python, C++ |
| 장비 | TurtleBot3, Dobot Magician Lite, Raspberry Pi 4, ESP32, LiDAR, 열화상 카메라 |
| 비전·AI | OpenCV, YOLOv8, TensorFlow Lite Micro |
| 통신 | UART, MQTT, ESP-NOW, WebSocket |
| 운영 | Ubuntu 22.04, Docker, FastAPI, GitHub Actions |

## 수상·발표

- 대구가톨릭대학교 인공지능 부트캠프 PBL **우수상** (2026.08.27)
- 한국컴퓨터종합학술대회 **KCC 2026** 포스터 발표, 제1저자

---

프로젝트별 문제, 해결 과정, 한계를 모은 문서: [Robotics Software Portfolio](https://github.com/spongebobDG/robotics-software-portfolio)
