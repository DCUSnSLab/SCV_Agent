# SCV_Agent

차량의 모니터링 agent다. ROS 2 토픽을 골라 줄이고 압축해서 서버로 보내고, 서버가 보낸 명령을 검사한 뒤 실행한다. 전송은 [tierlink](https://github.com/nevlife/tierlink)의 monitor 등급을 사용한다. 원격제어(teleop)가 사용하고 남은 대역폭만 사용하고, 큐가 쌓이면 먼저 줄인다.

이 브랜치(`jazzy`)는 ROS 2 Jazzy용 C++ 컴포넌트로 새로 만드는 중이다. 이전 Python 구현(FTA, MQTT)과 요구사항, 설계 문서는 `main` 브랜치에 있다.

## 구성

| 파일                        | 역할                                                                                              |
| --------------------------- | ------------------------------------------------------------------------------------------------- |
| `src/agent.hpp`             | 컴포넌트 `fleet_telemetry::Agent`. 스트림을 받아 보내고, 명령을 실행한다                          |
| `src/agent_config.hpp`      | 스트림 선언과 명령 레지스트리를 YAML에서 읽는다                                                   |
| `src/command_gate.hpp`      | 명령 형식과 검사(등록 여부, TTL, `cmd_id` 중복)                                                   |
| `src/rate_gate.hpp`         | 스트림마다 정한 주기로 거른다. 복사하기 전에 거르므로 고주기 토픽의 비용이 보내는 주기에 비례한다 |
| `src/zstd_codec.hpp`        | 원본 CDR을 zstd로 압축한다                                                                        |
| `src/range_codec.hpp`       | LiDAR 스캔을 거리 표로 바꿔 구간(sector)마다 따로 압축한다. 구간 하나를 잃어도 나머지는 압축 해제된다   |
| `src/send_command_main.cpp` | `send_command`. 명령 하나를 보내고 응답을 출력하는 디버깅 도구                                    |

## 동작

- 스트림은 `config/streams.yaml`에 적는다. 토픽마다 이름, 타입, delivery(`latest`, `reliable`, `frame`), 주기(`rate_hz`)를 정한다. agent는 토픽을 원본 CDR로 받아(`GenericSubscription`) 주기로 거르고 zstd로 압축한 뒤 monitor 등급으로 보낸다. 서버가 타입을 알도록 스트림 목록(`catalog`)을 주기마다 보낸다. 한 줄이 스트림 하나이고, 이름, 타입, 토픽, delivery를 탭으로 나눠 적는다.
- 보내는 양은 차량의 링크 관리자(tierlink의 `tierlink_edge`)가 정한다. Uplink가 100 ms마다 보낸 양, ack된 양, 지연을 보고하면, 링크 관리자가 차량 전체의 대역을 추정해 등급별 몫(budget)을 공지한다. 몫이 `link.budget_expires_ms` 동안 오지 않으면 agent 자신의 조절기(`Aimd`)로 전환한다.
- 서버 명령은 `streams.yaml`의 `commands`에 등록한 토픽에만 발행된다. 명령에는 TTL이 있어야 하고(최대 `command.max_ttl_ms`), 같은 `cmd_id`는 한 번만 실행된다. 결과(`done`, `unknown`, `expired`, `duplicate`, `invalid`)는 `result`로 돌려보낸다. 원격 정지는 `/teleop/stop`(`std_msgs/msg/Empty`)을 등록해 두는 것으로 처리한다. teleop_epoch의 `teleop_control`이 이 토픽을 받아 운전을 멈춘다.
- hunter_mux의 비상정지(`estop`), 해제(`estop_reset`), 모드 전환(`cmd_mode`)도 명령으로 등록돼 있다. 서버의 비상정지는 관제의 비상정지(`/remote/estop`)와 다른 토픽(`/remote/estop_server`)으로 보낸다. 그래서 hunter_mux의 `estop_status`가 비상정지를 건 쪽을 서버로 적는다. 비상정지는 해제 명령이 올 때까지 유지된다.
- hunter_mux의 상태(`mux_status`, `estop_status`)와 출력(`final_cmd`), 베이스의 보고(`hunter_status`)는 스트림으로 보낸다. 관제 프로그램은 이것으로 명령이 차량의 어느 단계까지 갔는지와 비상정지를 건 쪽을 보여 준다.

```bash
ros2 launch fleet_telemetry fleet_telemetry.launch.py [streams_file:=<file>.yaml]
send_command tcp/<server>:7447 scv/r01 stop 2000 0001000000   # std_msgs/Empty의 CDR
```

## 빌드와 테스트

```bash
colcon build --symlink-install --packages-select fleet_telemetry
colcon test --packages-select fleet_telemetry
colcon test-result --test-result-base build/fleet_telemetry
```

## LiDAR(PCD)

`range:`가 지정된 스트림은 CDR 대신 거리 표로 보낸다. 점군은 `flux_wrapper`로 구독하므로 `ENABLE_FLUX=1`이면 flux로, 아니면 ROS로 받는다. `velodyne_pointcloud`가 `organize_cloud`로 낸 점군(열마다 링 32개, float x, y, z, intensity와 uint16 ring)을 받아 다음처럼 만든다.

| 항목      | 내용                                                                                                    |
| --------- | ------------------------------------------------------------------------------------------------------- |
| 거리      | `step_m`(2 cm) 단위로 반올림하고, 링마다 열 방향 차이로 적는다                                          |
| 각도      | 링마다 고도각과 방위각 차이 하나, 열마다 방위각 하나(16비트). 수신 측은 이것으로 점마다 방향을 되살린다 |
| 반사 세기 | `intensity_bits`가 4이면 위 4비트만 유지한다                                                                |
| 압축      | 구간마다 zstd(`zstd_level`)                                                                             |
| 구간      | 열을 `sectors`개로 나눈다. 구간마다 고도각과 방위각 차이를 다시 적어서 하나만 받아도 압축 해제된다             |

SCV에서 녹화한 VLP-32C 스캔 50개로 잰 값이다.

| 설정                      | 스캔당 크기 | 오차 중앙값 | 오차 p99 |
| ------------------------- | ----------- | ----------- | -------- |
| 반사 세기 8비트, 구간 1개 | 85.2 KB     | 0.40 cm     | 0.82 cm  |
| 반사 세기 4비트, 구간 1개 | 56.0 KB     | 0.40 cm     | 0.82 cm  |
| 반사 세기 4비트, 구간 8개 | 57.4 KB     | 0.40 cm     | 0.82 cm  |

점은 하나도 누락되지 않았다. 원본 PointCloud2는 스캔당 약 1.2 MB다.

- `transport: udp`이면 best effort로 보내서 UDP 링크를 탄다. 조각은 데이터그램 하나에 들어가는 `link.udp_chunk_bytes`(1200)이고, `link.fec_group`마다 패리티 조각이 추가된다. TCP와 달리 앞의 구간이 늦어도 뒤의 구간이 기다리지 않는다.
- 구간은 `reliable` 큐에 들어간다. 큐가 차면 가장 오래된 구간부터 버린다.
- catalog에는 타입을 `fleet_telemetry/RangeSector`로 알린다. fleetd는 이 스트림을 zstd 압축을 해제하지 않고 받은 그대로 MCAP에 적는다.

아직 없는 것: 이미지 스트림(JPEG), 필드 값으로 거르는 샘플러(deadband, event), agent 자신의 상태(health) 스트림, 거리 표를 점군으로 되돌려 보여 주는 화면.
