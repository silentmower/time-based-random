# Time-Based Random Number Generator

A deterministic pseudo-random number generator (PRNG) seeded by the time of day. Every millisecond is mapped to a reproducible value—meaning the exact same timestamp will **always** produce the same output.

---

## Features

- **Real-Time Mode** – Continuously displays the number assigned to the current millisecond.
- **Specific Time Mode** – Query any exact timestamp (hour, minute, second, millisecond) to retrieve its corresponding number.
- **Live Plot Mode** – Visualize generated numbers updating in real time using Matplotlib.
- **History Mode** – Automatically log all generated values to a CSV file.
- **Custom Range Mode** – Constrain output to a user-defined interval (e.g., `100–500`).
- **Batch Mode** – Generate values across a specific time window (e.g., `12:00:00.000–12:00:05.000`) and export them to CSV.
- **Statistics Mode** – Analyze a sample set to compute minimum, maximum, mean, and median values.
- **Benchmark Mode** – Measure the generator's throughput and execution speed.

---

## Installation

Clone the repository and navigate to the project directory:

```bash
git clone [https://github.com/silentmower/time-based-random.git](https://github.com/silentmower/time-based-random.git)
cd time-based-random
```
