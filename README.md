# CPU Task Scheduling Simulator

An interactive, browser-based simulator that demonstrates how an operating system schedules processes on the CPU. Add processes, select a scheduling algorithm, and view the execution order through a Gantt chart along with waiting-time and turnaround-time calculations.

## Live Demo

After enabling GitHub Pages, the website will be available at:

**https://malothuvenkatesh61-ctrl.github.io/cpu-task-scheduling-simulator/**

## Features

- Add processes with a process ID, arrival time, burst time, and priority.
- Load sample processes or clear the process list.
- Simulate four CPU scheduling algorithms:
  - **First Come First Served (FCFS)**
  - **Shortest Job First (SJF)** — non-preemptive
  - **Priority Scheduling** — non-preemptive; a lower priority number means a higher priority
  - **Round Robin (RR)** — preemptive, with a configurable time quantum
- Display the execution sequence as a Gantt chart.
- Calculate each process's completion time, turnaround time, and waiting time.
- Display average waiting time, average turnaround time, and total simulated CPU time.

## Technologies Used

- HTML5 — page structure
- CSS3 — layout and styling
- JavaScript — scheduling logic, calculations, and interactive chart

## Getting Started

### Run locally

1. Download or clone this repository.
2. Open the project folder.
3. Open `index.html` in a modern web browser.

No installation, database, server, or additional packages are required.

### Use the simulator

1. Add processes by entering a unique process ID, arrival time, burst time, and priority.
2. Choose an algorithm.
3. If you choose Round Robin, enter a positive time quantum.
4. Click **Run simulation**.
5. Review the Gantt chart and performance report.

## Scheduling Metrics

- **Completion Time (CT):** The time at which a process finishes execution.
- **Turnaround Time (TAT):** Completion Time − Arrival Time.
- **Waiting Time (WT):** Turnaround Time − Burst Time.
- **Average Waiting Time:** Sum of all process waiting times ÷ number of processes.
- **Average Turnaround Time:** Sum of all process turnaround times ÷ number of processes.

## Project Structure

```
cpu-task-scheduling-simulator/
├── index.html
└── README.md
```

The website's HTML, CSS, and JavaScript are contained in `index.html`.

## Deployment with GitHub Pages

1. Open the repository on GitHub.
2. Go to **Settings → Pages**.
3. Under **Build and deployment**, choose **Deploy from a branch**.
4. Select the `main` branch and the `/ (root)` folder.
5. Click **Save** and wait for GitHub Pages to publish the site.

## Notes

This project is an educational simulation intended to help students understand basic CPU scheduling concepts. The simulator runs entirely in the browser and does not connect to or control the computer's actual CPU.

## Author

**Venkatesh Malothu**

GitHub: [@malothuvenkatesh61-ctrl](https://github.com/malothuvenkatesh61-ctrl)

---

If you find this project useful for learning, feel free to star the repository.
