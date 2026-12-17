# CPUlator EDF 스케줄러

RISC-V DE10-Lite에서 집합 A의 주기 태스크 네 개를 EDF(Earliest Deadline First)로 실행한다. [`edf_sched_A.c`](edf_sched_A.c) 한 파일에 스케줄러, 트랩 진입 어셈블리, VGA·JTAG UART 출력이 들어 있다.

## CPUlator에서 실행하기

1. [CPUlator RISC-V DE10-Lite](https://cpulator.01xz.net/?sys=rv32-de10-lite)를 연다.
2. Editor의 **Language**를 **C**로 바꾸고 `edf_sched_A.c` 전체를 복사해 붙여 넣는다.
3. **Settings → Debugging Checks**에서 아래 다섯 항목의 체크를 해제한다. 이 예제는 트랩에서 다음 태스크의 스택과 레지스터를 복원하는 방식으로 문맥을 교환한다.

   - Memory access to unallocated stack space
   - Interrupt nesting too deep
   - Interrupt clobbered sp, ra, or bad return
   - Interrupt clobbered a register
   - Interrupt handler executed too long

4. **Compile and Load (F5)**를 누른다. Messages에 `Compile succeeded.`가 뜨면 **Continue (F3)**로 실행한다.
5. **VGA pixel buffer**에서 위쪽부터 태스크 1~4의 실행 구간을 확인한다. **JTAG UART**에서 `START`, `END`, `CONTEXT SWITCH`, `DEADLINE MISS` 이벤트와 각 이벤트의 틱을 확인할 수 있다.

## 과제 3에서 EDF로 바꾼 네 곳

기존 RM 코드는 태스크의 주기와 실행 시간으로 우선순위를 정했다. EDF는 각 작업의 절대 마감 틱을 기준으로 다음 태스크를 고른다.

| 위치 | 동작 |
| --- | --- |
| [`tcb_t`](edf_sched_A.c#L55) | 작업의 절대 마감 틱을 `deadline`에 저장한다. |
| [`create_task()`](edf_sched_A.c#L407) | 틱 0에 준비되는 첫 작업의 마감을 태스크의 주기로 초기화한다. |
| [`release_tasks()`](edf_sched_A.c#L246) | 새 작업의 마감을 `릴리스 틱 + 주기`로 갱신한다. 주기 경계에서 기존 작업의 남은 실행 시간이 양수면 누적 `miss`를 증가시킨다. 남은 실행 시간이 0이고 태스크가 아직 대기 상태로 전환되기 전이면 `pending`에 다음 작업을 기록한다. |
| [`higher_prio()`](edf_sched_A.c#L235) | 절대 마감이 빠른 태스크를 고른다. 마감이 같으면 현재 실행 중인 태스크를, 두 후보 모두 실행 중이 아니면 번호가 작은 태스크를 우선한다. |

## 집합 A 실행 결과

| 태스크 | 주기 (틱) | 실행 시간 (틱) | 틱 477의 누적 `miss` |
| --- | ---: | ---: | ---: |
| 1 | 159 | 32 | 0 |
| 2 | 134 | 25 | 0 |
| 3 | 113 | 21 | 0 |
| 4 | 95 | 18 | 0 |

CPUlator에서 틱 95에 태스크 4가 다시 준비됐을 때, 태스크 1의 마감은 159틱이고 태스크 4의 마감은 `95 + 95 = 190`틱이었다. EDF는 태스크 1을 계속 실행했고, JTAG UART에서 아래 순서를 확인했다.

```text
[0064] TASK 1 START
[0096] TASK 1 END
[0096] CONTEXT SWITCH TO 4
[0096] TASK 4 START
```

기존 RM 실행의 UART에는 159틱에 태스크 1의 `DEADLINE MISS`가 찍혔다. EDF 실행에서는 틱 477까지 처리가 끝난 시점에 멈춰 `tick_count = 477`과 `tcb[1]`부터 `tcb[4]`까지의 `miss` 필드를 메모리에서 확인했다. **0~477틱의 누적 마감 실패는 0건이었다.**
