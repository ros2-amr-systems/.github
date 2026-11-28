### 스캔하고, 나누고, 안전하게 옮깁니다.

ROS 2 Jazzy 기반으로 PinkyPro 로봇 2대(D2C7 · E0F3)가 SIFT 병합 지도 위에서 구역을 분담 순찰하고, 상자를 자율 감지·검증해 온보드 안전 가드로 모서리 회수 구역까지 2단계 운반하는 다중 AMR 시스템을 개발합니다.

<p align="center">
  <a href="https://github.com/ros2-amr-systems/ros2-amr-systems/raw/main/assets/pinkypro_dual_demo.mp4">
    <img src="https://raw.githubusercontent.com/ros2-amr-systems/ros2-amr-systems/main/assets/pinkypro_scenario.gif" alt="PinkyPro 다중 AMR 시나리오 모션" width="880"/>
  </a>
</p>

### 동작 흐름

`A/B 구역 순찰` → `라이다·카메라 2차 검증` → `1단계 벽 우선 운반 (온보드 가드 ≤0.045m/s)` → `측면 우회 재정렬` → `2단계 모서리 안착 (DONE)` → `안전 후진 · 순찰 복귀`

*시나리오 개념 모션이며 실제 장비의 치수·궤적·속도와 다릅니다. 이미지를 누르면 실물 자율주행 × 3D 관제 스튜디오 통합 MP4 원본을 볼 수 있습니다.*

---

**기술 스택**: `ROS 2 Jazzy` · `Python 3.12` · `RPLidar (sllidar_ros2)` · `RealSense D455f` · `OpenCV SIFT` · `Three.js 3D Digital Twin`

**핵심 저장소**: [`ros2-amr-systems/ros2-amr-systems`](https://github.com/ros2-amr-systems/ros2-amr-systems) · **팀원 (4인)**: 이창환 · 김나은 · 김병용 · 주만기
