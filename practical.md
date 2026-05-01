#  Operating Systems Assignment

##  Q1. Round Robin (RR) CPU Scheduling Program in C

###  Description

Round Robin Scheduling is a preemptive CPU scheduling algorithm where each process is assigned a fixed time slot (Time Quantum). Processes are executed in a cyclic order.

###  C Program

```c
#include <stdio.h>

struct Process {
    int pid;
    int burst_time;
    int remaining_time;
    int waiting_time;
    int turnaround_time;
};

int main() {
    int n, tq, time = 0, remain;
    struct Process p[20];

    printf("Enter number of processes: ");
    scanf("%d", &n);

    remain = n;

    for(int i = 0; i < n; i++) {
        p[i].pid = i + 1;
        printf("Enter burst time for P%d: ", p[i].pid);
        scanf("%d", &p[i].burst_time);
        p[i].remaining_time = p[i].burst_time;
    }

    printf("Enter Time Quantum: ");
    scanf("%d", &tq);

    while(remain != 0) {
        for(int i = 0; i < n; i++) {
            if(p[i].remaining_time > 0) {
                if(p[i].remaining_time <= tq) {
                    time += p[i].remaining_time;
                    p[i].remaining_time = 0;
                    p[i].turnaround_time = time;
                    remain--;
                } else {
                    time += tq;
                    p[i].remaining_time -= tq;
                }
            }
        }
    }

    for(int i = 0; i < n; i++) {
        p[i].waiting_time = p[i].turnaround_time - p[i].burst_time;
    }

    printf("\nPID\tBT\tWT\tTAT\n");
    for(int i = 0; i < n; i++) {
        printf("P%d\t%d\t%d\t%d\n",
               p[i].pid,
               p[i].burst_time,
               p[i].waiting_time,
               p[i].turnaround_time);
    }

    return 0;
}
```

---

##  Q2. FCFS Scheduling Calculation

###  Given Data

| Process | Arrival Time (AT) | Burst Time (BT) |
| ------- | ----------------- | --------------- |
| P1      | 0                 | 2               |
| P2      | 1                 | 2               |
| P3      | 5                 | 3               |
| P4      | 6                 | 4               |

---

###  Gantt Chart

```
0–2   P1
2–4   P2
4–5   Idle
5–8   P3
8–12  P4
```

---

###  Completion Time (CT)

| Process | CT |
| ------- | -- |
| P1      | 2  |
| P2      | 4  |
| P3      | 8  |
| P4      | 12 |

---

###  Turnaround Time (TAT = CT - AT)

| Process | TAT |
| ------- | --- |
| P1      | 2   |
| P2      | 3   |
| P3      | 3   |
| P4      | 6   |

---

###  Waiting Time (WT = TAT - BT)

| Process | WT |
| ------- | -- |
| P1      | 0  |
| P2      | 1  |
| P3      | 0  |
| P4      | 2  |

---

###  Final Result

* **Waiting Time:** 0, 1, 0, 2
* **Turnaround Time:** 2, 3, 3, 6

---

##  Q3. Page Replacement Algorithms

###  Given

* **Reference String:**
  `1, 2, 3, 4, 1, 2, 5, 1, 2, 3, 4, 5`
* **Number of Frames:** 3

---

###  Results

| Algorithm | Page Faults |
| --------- | ----------- |
| FIFO      | 9           |
| LRU       | 8           |
| MRU       | 10          |
| Optimal   | 7           |

---

###  Explanation

* **FIFO (First In First Out):** Replaces the oldest page.
* **LRU (Least Recently Used):** Replaces the least recently accessed page.
* **MRU (Most Recently Used):** Replaces the most recently used page.
* **Optimal:** Replaces the page that will not be used for the longest time in the future.

---
