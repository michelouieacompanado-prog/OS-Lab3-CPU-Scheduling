# OS Laboratory Activity 3
## Multilevel Queue and Real-Time CPU Scheduling

### Student Information
- Name: <your name>
- Course and Section: <your course & year/section>
- Instructor: <instructor name>
- Date Submitted: <date>

### I. Introduction
This laboratory activity implements and simulates Multilevel Queue (MLQ) scheduling and two real-time scheduling algorithms, Rate Monotonic Scheduling (RMS) and Earliest Deadline First (EDF), in Python. Gantt charts and performance metrics are used to analyze how each algorithm schedules work, and GitHub is used to manage and document the outputs.

### II. Objectives
1. Explain the operation of MLQ, RMS, and EDF scheduling.
2. Implement MLQ using Round Robin and FCFS.
3. Implement preemptive RMS and EDF simulations.
4. Generate and interpret Gantt charts.
5. Calculate CPU utilization, waiting time, turnaround time, and deadline compliance.
6. Create and manage a GitHub repository with source code and documentation.

### III. Scheduling Algorithms
1. **Multilevel Queue** - processes are permanently assigned to queues; Queue 1 (interactive, Round Robin, quantum = 2 ms) has strict priority over Queue 2 (batch, FCFS).
2. **Rate Monotonic Scheduling** - fixed-priority preemptive; shorter period = higher priority.
3. **Earliest Deadline First** - dynamic-priority preemptive; the ready job with the earliest absolute deadline runs first.

### IV. Program Implementation
- `multilevel_queue/mlq.py`: simulates 1 ms at a time. Newly arrived processes join their queue; if Queue 1 has work it always runs (RR, quantum 2, preempting any running Queue 2 process); otherwise Queue 2 runs FCFS and resumes with its remaining burst after being interrupted.
- `real_time_scheduling/rms.py`: every periodic release is a separate job (release, absolute deadline, remaining time). Each ms, the ready job whose task has the shortest period runs.
- `real_time_scheduling/edf.py`: same job model, but each ms the ready job with the earliest absolute deadline runs (ties: earlier release, then task ID).

### V. Test Data
**MLQ**
| Process | Arrival (ms) | Burst (ms) | Queue |
|---|---|---|---|
| P1 | 0 | 5 | 1 |
| P2 | 1 | 4 | 1 |
| P3 | 0 | 6 | 2 |
| P4 | 2 | 3 | 2 |
| P5 | 3 | 2 | 1 |

**RMS and EDF** (simulation time = 20 ms)
| Task | C | T | D |
|---|---|---|---|
| T1 | 1 | 4 | 4 |
| T2 | 1 | 5 | 5 |
| T3 | 2 | 10 | 10 |

### VI. Results and Discussion
**MLQ Gantt chart**
```
| P1 [0-2] | P2 [2-4] | P1 [4-6] | P5 [6-8] | P2 [8-10] | P1 [10-11] | P3 [11-17] | P4 [17-20] |
```
| PID | AT | BT | CT | TAT | WT |
|---|---|---|---|---|---|
| P1 | 0 | 5 | 11 | 11 | 6 |
| P2 | 1 | 4 | 10 | 9 | 5 |
| P3 | 0 | 6 | 17 | 17 | 11 |
| P4 | 2 | 3 | 20 | 18 | 15 |
| P5 | 3 | 2 | 8 | 5 | 3 |

Average turnaround time = 12.0 ms; average waiting time = 8.0 ms.
All Queue 1 processes (P1, P2, P5) finish by t = 11; the Queue 2 processes (P3, P4) only run after Queue 1 is empty, so they wait the longest. P3 is ready at t = 0 but does not start until t = 11.

**RMS / EDF**
- CPU utilization = 1/4 + 1/5 + 2/10 = 65%.
- RMS bound for n = 3 is about 77.98%, so the RMS sufficient test passes. EDF requires U <= 100%, so it passes.
- Gantt chart (identical for both algorithms on this task set):
```
| T1 [0-1] | T2 [1-2] | T3 [2-4] | T1 [4-5] | T2 [5-6] | IDLE [6-8] | T1 [8-9] | IDLE [9-10] | T2 [10-11] | T3 [11-12] | T1 [12-13] | T3 [13-14] | IDLE [14-15] | T2 [15-16] | T1 [16-17] | IDLE [17-20] |
```
- All 11 task instances meet their deadlines: **0 deadline misses** for both RMS and EDF.
- The schedules match here because the task set is lightly loaded (65%) and ties/priorities happen to resolve the same way. They can diverge on heavier task sets.

Screenshots of each execution are in `screenshots/`. Raw outputs are in `outputs/`.

### VII. Algorithm Comparison
| Criteria | MLQ | RMS | EDF |
|---|---|---|---|
| Scheduling basis | Queue priority | Task period | Absolute deadline |
| Priority assignment | Fixed queue priority | Fixed task priority | Dynamic task priority |
| Scheduling type | Depends on queue policy | Preemptive | Preemptive |
| Main application | Process classification | Periodic real-time tasks | Deadline-based real-time tasks |
| Deadline monitoring | Not inherent | Yes | Yes |

### VIII. Conclusion
<write 3-5 sentences in your own words: what you learned about queue-based vs. deadline-based scheduling, how to read Gantt charts, how utilization tests work, and how you used Git/GitHub.>

---

## Guide Questions
**37. MLQ vs. Multilevel Feedback Queue?** In MLQ a process is permanently assigned to one queue. In MLFQ processes can move between queues based on their behavior (e.g., a CPU-hungry process is demoted, a process that waits too long is promoted).

**38. Why different algorithms per queue?** Different process types have different needs: interactive processes need fast response (Round Robin gives short, frequent turns), while batch processes care about throughput and low overhead (FCFS is simple and has no context-switch churn).

**39. How does RMS pick the first task?** It gives the CPU to the ready task with the shortest period.

**40. Why is RMS fixed-priority?** Priority depends only on the task's period, which never changes, so every job of a task always has the same priority.

**41. How does EDF pick the next task?** It runs the ready job with the earliest absolute deadline (release time + relative deadline).

**42. Why is EDF dynamic-priority?** A job's priority depends on its absolute deadline, which differs for each job instance and changes relative to other jobs over time. A task's priority is therefore not fixed.

**43. New task with an earlier deadline under EDF?** It preempts the running task immediately; the preempted job keeps its remaining time and resumes later.

**44. Why is CPU utilization important?** It indicates whether the task set can be scheduled at all. If total demand exceeds the available CPU time, deadlines must be missed. Utilization tests give quick schedulability checks.

**45. Can U < 100% still miss a deadline?** Yes. Under RMS, a task set above the sufficient bound may fail (e.g., U between ~78% and 100% with harmonic-unfriendly periods). Deadlines can also be missed if deadlines are shorter than periods, if tasks block on shared resources (priority inversion), if there are context-switch or interrupt overheads, or if tasks are non-preemptible. With EDF, U <= 100% guarantees schedulability only under the classical assumptions (independent, preemptible tasks, one CPU, D = T, no overhead).

**46. RMS or EDF?** EDF is better for pure schedulability: it can use up to 100% of the CPU. RMS is simpler, more predictable, easier to implement with fixed priorities, and degrades more gracefully under overload. For the given task set either works, so I would recommend EDF when maximum utilization matters and RMS when simplicity and predictability matter.
