# CS411 Spring 2027 · Lab 4: The Parallel Loop

Read the included handout. Complete the TODO in `src/transform.cpp`; keep the sequential reference path and the `transform_image` API.

```sh
cmake -S . -B build
cmake --build build
ctest --test-dir build --output-on-failure
./build/lab4
```

The unchanged starter builds, but its public test fails because it has not used multiple OpenMP workers. The program prints CSV rows for 1, 2, 4, and 8 requested workers. Use those rows for your timing evidence; run more than once before interpreting scaling.

## Getting your own copy

Make your own copy with **Use this template** (create it under your own account), clone it, and do all your work there. Before you push, run `git remote -v` and make sure `origin` is your repo, not this one.

No template button? Create an empty repo on your account and run:

```sh
git clone https://github.com/CS-USI/cs411-2027sp-lab04-the-parallel-loop.git
cd cs411-2027sp-lab04-the-parallel-loop
git remote rename origin upstream
git remote add origin <your-empty-repo-url>
git push -u origin HEAD
```

Submit your repo URL and everything the handout asks for on Blackboard.

