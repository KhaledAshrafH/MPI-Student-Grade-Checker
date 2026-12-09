<div align="center">

<img src="MPI-Student-Grade-Checker-cover-rounded.png" alt="MPI Student Grade Checker cover" width="100%" />

# MPI Student Grade Checker

**Master–worker MPI program in C: rank 0 splits a class's grades among worker processes with point-to-point messages, each worker marks its students pass or fail, and rank 0 sums the results.**

<p>
  <img src="https://img.shields.io/badge/C-A8B9CC?style=for-the-badge&logo=c&logoColor=black" alt="C" />
  <img src="https://img.shields.io/badge/MPI-00599C?style=for-the-badge" alt="MPI" />
</p>

<a href="https://khaledashraf.vercel.app/en/projects/mpi-student-grade-checker"><b>Portfolio</b></a> &nbsp;•&nbsp; <a href="https://github.com/KhaledAshrafH/MPI-Student-Grade-Checker/issues"><b>Report an Issue</b></a>

</div>

---

## 📖 About

A **master–worker** MPI program in C that marks a class's exam results in parallel. The master process (rank 0) reads every student's ID and grade from `students.txt`, splits the class among the worker processes and sends each worker its share with **point-to-point messages**. Each worker decides pass or fail for its students (pass mark **60**), prints one line per student and returns its pass count. The master adds the counts and prints the class total.

## ✨ Highlights

- **Master–worker pattern** on `MPI_COMM_WORLD`: rank 0 only distributes and aggregates, ranks 1…p−1 do the marking.
- **Explicit message protocol** with `MPI_Send` / `MPI_Recv`: a count message first, then two arrays of exactly that length.
- **Static load balancing**: the master computes one share per worker before sending anything (10 / 10 with 2 workers, 5 / 5 / 5 / 5 with 4).
- **Partial-result aggregation**: each worker sends back a single integer, and the master sums them.
- **Hand-written parser** that splits each `ID grade` line at the space.

## 🔄 Message Protocol

```mermaid
sequenceDiagram
    participant M as rank 0 (master)
    participant W as rank i (worker)
    M->>M: read students.txt, compute shares
    M->>W: count (1 int)
    M->>W: grades[count]
    M->>W: IDs[count]
    W->>W: grade ≥ 60 → Passed, else Failed
    W-->>M: pass count (1 int)
    M->>M: sum the counts, print the total
```

| # | Direction | Buffer | Type × count | Tag |
|:-:|---|---|---|:-:|
| 1 | master → worker *i* | share size | `MPI_INT` × 1 | 0 |
| 2 | master → worker *i* | grades of the share | `MPI_INT` × share | 0 |
| 3 | master → worker *i* | IDs of the share | `MPI_INT` × share | 0 |
| 4 | worker *i* → master | students passed | `MPI_INT` × 1 | 0 |

MPI keeps messages between the same pair of ranks with the same tag in order, so one tag is enough for the three-message sequence. The master sends to the workers in rank order, then collects message 4 from each worker in rank order.

## 🖥️ Example

`students.txt` holds one `ID grade` pair per line (exactly 20 lines):

```text
20230001 95
20230002 60
20230003 47
...
```

<details>
<summary>The full 20-student sample file used below</summary>

```text
20230001 95
20230002 60
20230003 47
20230004 82
20230005 59
20230006 73
20230007 38
20230008 88
20230009 66
20230010 91
20230011 54
20230012 70
20230013 61
20230014 45
20230015 99
20230016 77
20230017 30
20230018 64
20230019 58
20230020 85
```

</details>

A run with **3 processes** (1 master + 2 workers). Lines from different ranks are interleaved, because the workers print at the same time:

```console
$ mpirun -np 3 ./grade_checker
master send 10 to process 1
20230001 Passed The Exam
20230002 Passed The Exam
20230003 Failed. Please Repeat The Exam
master send 10 to process 2
20230011 Failed. Please Repeat The Exam
20230012 Passed The Exam
20230013 Passed The Exam
20230014 Failed. Please Repeat The Exam
20230015 Passed The Exam
20230016 Passed The Exam
20230017 Failed. Please Repeat The Exam
20230018 Passed The Exam
20230019 Failed. Please Repeat The Exam
20230020 Passed The Exam
Total Number Of Students Passed The Exam is 13 out of 20
20230004 Passed The Exam
20230005 Failed. Please Repeat The Exam
20230006 Passed The Exam
20230007 Failed. Please Repeat The Exam
20230008 Passed The Exam
20230009 Passed The Exam
20230010 Passed The Exam
```

## 🛠️ Tech Stack

| Area | Technologies |
|---|---|
| **Language** | C99 |
| **Parallelism** | MPI point-to-point: MPI_Send, MPI_Recv |
| **Build** | mpicc, CMakeLists.txt (CLion project) |
| **Concepts** | Master–worker pattern, Static load balancing, Partial-result aggregation |

## 📁 Project Structure

```text
MPI-Student-Grade-Checker
├── main.c           # master (read, split, send, aggregate) and worker (mark, reply)
└── CMakeLists.txt   # CLion project (C99)
```

## 🚀 Getting Started

**Prerequisites:** an MPI implementation (Open MPI or MPICH).

```bash
git clone https://github.com/KhaledAshrafH/MPI-Student-Grade-Checker.git
cd MPI-Student-Grade-Checker
mpicc -std=c99 -O2 main.c -o grade_checker
# create students.txt here (20 lines of "ID grade", see the sample above)
mpirun -np 3 ./grade_checker
```

> [!NOTE]
> `students.txt` is not in the repository, so create it first; without it the master prints `error` and exits before the workers get any data. The program needs at least 2 processes. Until the offset fix in the Roadmap, use a process count that splits the 20 students evenly: `-np 2`, `3`, `5`, `6`, `11` or `21`.

## 👥 Team

| Name | GitHub |
|---|---|
| Khaled Ashraf Hanafy | [@KhaledAshrafH](https://github.com/KhaledAshrafH) |
| Ahmed Sayed Hassan | [@AhmedSayed117](https://github.com/AhmedSayed117) |
| Samah Moustafa Hussien | [@SamahMoustafa](https://github.com/SamahMoustafa) |

## 📄 License

Distributed under the **MIT License**. See [`LICENSE.md`](LICENSE.md) for details.

---

<div align="center">
  <sub>Built by <a href="https://github.com/KhaledAshrafH">Khaled Ashraf</a> &nbsp;·&nbsp; <a href="https://khaledashraf.vercel.app/en">Portfolio</a> &nbsp;·&nbsp; <a href="https://linkedin.com/in/5aleda4rf">LinkedIn</a></sub>
  <br />
  <sub>If you find this project useful, consider giving it a ⭐</sub>
</div>
