<div align="center">

# OS Laboratory Activity 3
## Multilevel Queue and Real-Time CPU Scheduling

![Python](https://img.shields.io/badge/Python-3.x-3776AB?logo=python&logoColor=white)
![Environment](https://img.shields.io/badge/Environment-GitHub%20Codespaces-181717?logo=github&logoColor=white)
![Course](https://img.shields.io/badge/Course-BCA151%20Operating%20Systems%20Lab-8B0000)
![Programs](https://img.shields.io/badge/Programs-3-blue)
![Topic](https://img.shields.io/badge/Topic-CPU%20Scheduling-orange)
![Algorithms](https://img.shields.io/badge/Algorithms-MLQ%20%7C%20RMS%20%7C%20EDF-blue)
![Scheduling](https://img.shields.io/badge/Scheduling-Preemptive-8A2BE2)
![Time Step](https://img.shields.io/badge/Time%20Step-1%20ms-informational)
![CPU Utilization](https://img.shields.io/badge/CPU%20Utilization-65%25-informational)
![Deadline Misses](https://img.shields.io/badge/Deadline%20Misses-0-brightgreen)
![Dependencies](https://img.shields.io/badge/Dependencies-None-lightgrey)
![Status](https://img.shields.io/badge/Status-Completed-success)

**Mindanao State University - Iligan Institute of Technology**
College of Computer Studies, Department of Computer Applications

</div>

---

## Student Information
- **Name:** Miche Louie B. Acompañado
- **Course and Section:** BCA151 - B186.1
- **Instructor:** Maria Fe Bahinting
- **Date Submitted:** November 14, 2026

## Table of Contents
1. [Introduction](#i-introduction)
2. [Objectives](#ii-objectives)
3. [Scheduling Algorithms](#iii-scheduling-algorithms)
4. [Program Implementation](#iv-program-implementation)
5. [Test Data](#v-test-data)
6. [Results and Discussion](#vi-results-and-discussion)
7. [Algorithm Comparison](#vii-algorithm-comparison)
8. [Conclusion](#viii-conclusion)
9. [Guide Questions](#guide-questions)
10. [Repository Structure and How to Run](#repository-structure-and-how-to-run)

---

## I. Introduction
This laboratory activity is about simulating CPU scheduling in Python. I implemented **Multilevel Queue (MLQ)** scheduling, which sorts processes into queues that each have their own scheduling policy, and two real-time algorithms, **Rate Monotonic Scheduling (RMS)** and **Earliest Deadline First (EDF)**, which schedule periodic tasks that must finish before their deadlines. For each program I generated a Gantt chart and calculated metrics such as turnaround time, waiting time, CPU utilization, and deadline compliance. I also used GitHub to organize and document everything.

## II. Objectives
1. Explain how Multilevel Queue, RMS, and EDF scheduling work.
2. Implement MLQ scheduling using Round Robin and FCFS.
3. Implement preemptive RMS and EDF simulations in Python.
4. Generate and interpret Gantt charts of process and task execution.
5. Calculate CPU utilization, waiting time, turnaround time, and deadline compliance.
6. Create and manage a GitHub repository containing the source code and documentation.

## III. Scheduling Algorithms

### 1. Multilevel Queue Scheduling
Processes are permanently assigned to a queue based on their type. Each queue has its own algorithm, and the queues themselves are prioritized.
- **Queue 1 (interactive):** Round Robin, time quantum = 2 ms, higher priority.
- **Queue 2 (batch):** First Come, First Served, lower priority.
- Queue 1 has strict priority, so a newly arriving Queue 1 process can preempt a running Queue 2 process. The Queue 2 process resumes later with its remaining burst time.

### 2. Rate Monotonic Scheduling (RMS)
A fixed-priority preemptive algorithm for periodic tasks. The task with the **shortest period** gets the highest priority, and that priority never changes.

### 3. Earliest Deadline First (EDF)
A dynamic-priority preemptive algorithm. The ready job with the **earliest absolute deadline** runs first, where *absolute deadline = release time + relative deadline*.

## IV. Program Implementation
All three programs advance time in **1 ms steps** and ignore context-switching overhead. They use only standard Python, so no external libraries are needed.

| Program | How it works |
|---|---|
| `multilevel_queue/mlq.py` | At each millisecond, newly arrived processes are added to Queue 1 or Queue 2. If Queue 1 has work, it runs (Round Robin with a 2 ms quantum). Only when Queue 1 is empty does Queue 2 run, in FCFS order. A Queue 2 process keeps its remaining burst time when interrupted. The program records a Gantt chart and computes completion, turnaround, and waiting times. |
| `real_time_scheduling/rms.py` | Every periodic release is created as a separate job with its own release time, absolute deadline, and remaining execution time. At each millisecond, the ready job whose task has the shortest period runs. Unfinished jobs are kept, not discarded. |
| `real_time_scheduling/edf.py` | Uses the same job model as RMS, but at each millisecond it picks the ready job with the earliest absolute deadline. Ties are broken by earlier release time, then by task ID. |

Formulas used:
- Turnaround time = completion time - arrival time
- Waiting time = turnaround time - burst time
- CPU utilization: U = Σ(Cᵢ / Tᵢ)
- RMS sufficient bound: U ≤ n(2^(1/n) - 1), which is about 77.98% for n = 3
- EDF test: U ≤ 1 (100%)

## V. Test Data

### MLQ Dataset (quantum = 2 ms)
| Process | Arrival Time (ms) | Burst Time (ms) | Queue |
|---|---|---|---|
| P1 | 0 | 5 | 1 |
| P2 | 1 | 4 | 1 |
| P3 | 0 | 6 | 2 |
| P4 | 2 | 3 | 2 |
| P5 | 3 | 2 | 1 |

### RMS and EDF Dataset (simulation time = 20 ms)
| Task | Execution Time (C) | Period (T) | Relative Deadline (D) |
|---|---|---|---|
| T1 | 1 ms | 4 ms | 4 ms |
| T2 | 1 ms | 5 ms | 5 ms |
| T3 | 2 ms | 10 ms | 10 ms |

## VI. Results and Discussion

### A. Multilevel Queue
![MLQ output](screenshots/mlq.PNG)

**Gantt chart**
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

**Average turnaround time:** 12.0 ms  |  **Average waiting time:** 8.0 ms

**Discussion:** P3 is already in Queue 2 at time 0, but it only starts at 11 ms because all Queue 1 processes (P1, P2, P5) take the CPU first. P1 and P2 take turns in 2 ms slices, and P5 runs when it reaches the front of Queue 1. Queue 2 only runs once Queue 1 is empty, so P3 and P4 have the highest waiting times (11 ms and 15 ms). This confirms that Queue 1 has strict priority over Queue 2, and the cost is that batch processes wait longer.

### B. Rate Monotonic Scheduling
![RMS output](screenshots/rms.PNG)

- **Priority order:** T1 > T2 > T3 (shorter period = higher priority)
- **CPU utilization:** 1/4 + 1/5 + 2/10 = 0.65 = **65%**
- **RMS sufficient bound (n = 3):** 77.98%, so the sufficient-bound test **passes**

**Gantt chart**
```
| T1 [0-1] | T2 [1-2] | T3 [2-4] | T1 [4-5] | T2 [5-6] | IDLE [6-8] | T1 [8-9] | IDLE [9-10] | T2 [10-11] | T3 [11-12] | T1 [12-13] | T3 [13-14] | IDLE [14-15] | T2 [15-16] | T1 [16-17] | IDLE [17-20] |
```

**Deadline results:** All 11 task instances finished before their deadlines, so there were **0 deadline misses**. T3 was never interrupted in its first run (2-4 ms), but in its second instance it was split (11-12 and 13-14) because T1 was released at 12 ms and preempted it.

### C. Earliest Deadline First
![EDF output](screenshots/edf.PNG)

- **CPU utilization:** 65%
- **EDF test (U ≤ 100%):** **passes**

**Gantt chart**
```
| T1 [0-1] | T2 [1-2] | T3 [2-4] | T1 [4-5] | T2 [5-6] | IDLE [6-8] | T1 [8-9] | IDLE [9-10] | T2 [10-11] | T3 [11-12] | T1 [12-13] | T3 [13-14] | IDLE [14-15] | T2 [15-16] | T1 [16-17] | IDLE [17-20] |
```

**Deadline results:** All 11 task instances met their deadlines, so there were **0 deadline misses**.

**Discussion:** The RMS and EDF Gantt charts came out identical for this task set. This is because the system is lightly loaded (65%), and in every ms where more than one job was ready, the shortest-period job also happened to have the earliest deadline. The two algorithms would differ on a heavier workload, as shown in Guide Question 45.

## VII. Algorithm Comparison

| Criteria | MLQ | RMS | EDF |
|---|---|---|---|
| Scheduling basis | Queue priority | Task period | Absolute deadline |
| Priority assignment | Fixed queue priority | Fixed task priority | Dynamic task priority |
| Scheduling type | Depends on queue policy | Preemptive | Preemptive |
| Main application | Process classification | Periodic real-time tasks | Deadline-based real-time tasks |
| Deadline monitoring | Not inherent | Yes | Yes |
| Utilization guarantee | Not applicable | Sufficient bound: 77.98% for 3 tasks (approaches about 69.3% as the number of tasks grows) | Up to 100% |

## VIII. Conclusion
In this activity I learned how a scheduler decides who gets the CPU next, and that the answer depends on what the system is trying to achieve. MLQ separates interactive and batch work, which gives fast service to interactive processes but makes batch processes wait. RMS and EDF are designed for tasks with deadlines. RMS is simple because priorities are fixed by period, while EDF is more flexible because it reorders by deadline and can use the CPU fully. I also practiced writing simulations in Python, reading Gantt charts, calculating turnaround time, waiting time, and utilization, and using GitHub to organize and document my work.

---

## Guide Questions

**37. What is the main difference between Multilevel Queue and Multilevel Feedback Queue scheduling?**
In Multilevel Queue scheduling, a process is permanently assigned to one queue and stays there. In Multilevel Feedback Queue scheduling, a process can move between queues depending on its behavior. For example, a process that uses too much CPU time can be moved down, and one that has waited too long can be moved up.

**38. Why does MLQ use different scheduling algorithms for different process queues?**
Different types of processes have different needs. Interactive processes need quick response times, so Round Robin works well for them. Batch processes care more about finishing the work efficiently, so simple FCFS is enough and avoids extra context switching.

**39. How does RMS determine which task receives the CPU first?**
It gives the CPU to the ready task with the shortest period. In this lab, T1 (4 ms) goes first, then T2 (5 ms), then T3 (10 ms).

**40. Why is RMS considered a fixed-priority scheduling algorithm?**
Priority is based only on a task's period, and the period never changes. Every job of a task therefore has the same priority for the whole run.

**41. How does EDF determine which task should execute next?**
EDF looks at all the ready jobs and picks the one with the earliest absolute deadline (release time + relative deadline).

**42. Why is EDF considered a dynamic-priority scheduling algorithm?**
A job's priority depends on its absolute deadline, and every job has a different one, so a task does not keep the same priority. For example, if T2's job released at 10 ms (deadline 15) and T1's job released at 12 ms (deadline 16) were both waiting, EDF would run T2 first even though T1 has the shorter period. In RMS, T1 would always win. In EDF, which task is the most urgent keeps changing as new jobs are released.

**43. What happens when a newly released task has an earlier deadline than the currently running task under EDF?**
The new task preempts the running one right away. The preempted job keeps its remaining execution time and continues later when it has the earliest deadline among the ready jobs.

**44. Why is CPU utilization important in real-time scheduling?**
Utilization shows how much of the CPU's time the tasks need. If the total demand is more than 100%, deadlines will be missed no matter what algorithm is used. It also gives a quick way to check schedulability, using the RMS bound or the EDF limit of 100%, before running the system.

**45. Can a task set with CPU utilization below 100% still miss a deadline? Explain the conditions under which this may happen.**
Yes. Under RMS, a task set can have utilization below 100% and still miss a deadline if it goes above what fixed priorities can handle. For example, take T1 (C = 2, T = 5) and T2 (C = 4, T = 7). Utilization is 2/5 + 4/7 ≈ 97.1%, which is above the RMS bound of about 82.8% for two tasks. Under RMS, T1 keeps preempting T2, so by time 7, T2 has only received 3 of its 4 ms and misses its deadline. EDF can schedule this same set because the utilization is under 100%. Deadlines can also be missed below 100% when relative deadlines are shorter than periods, when tasks share resources and block each other (priority inversion), when there is context-switch or interrupt overhead, or when tasks cannot be preempted.

**46. Which algorithm would you recommend for periodic real-time tasks, RMS or EDF? Justify your answer.**
I would recommend **EDF** when the goal is to get the most out of the CPU, because it can schedule any task set up to 100% utilization (under the classical assumptions), while RMS is only guaranteed up to about 69% to 83% by the bound. RMS is still a good choice when simplicity and predictability matter, since its fixed priorities are easy to implement and it behaves more predictably during overload. For the task set in this lab (65% utilization), both worked with no deadline misses, so either is acceptable. If the system were heavily loaded, I would choose EDF.

---

## Repository Structure and How to Run

```
OS-Lab3-CPU-Scheduling/
├── README.md
├── multilevel_queue/
│   └── mlq.py
├── real_time_scheduling/
│   ├── rms.py
│   └── edf.py
├── outputs/
│   ├── mlq_output.txt
│   ├── rms_output.txt
│   └── edf_output.txt
└── screenshots/
    ├── mlq.PNG
    ├── rms.PNG
    └── edf.PNG
```

**Requirements:** Python 3.x. No external libraries.

```bash
python multilevel_queue/mlq.py
python real_time_scheduling/rms.py
python real_time_scheduling/edf.py
```

## Deliverables Checklist
- [x] GitHub repository (public) with source code and documentation
- [x] MLQ program
- [x] RMS program
- [x] EDF program
- [x] Gantt charts for all algorithms
- [x] Output files
- [x] Screenshots of successful execution
- [x] README with analysis, comparison, guide question answers, and conclusion
