---
title: DDR4 2400 MT/s vs 2666 MT/s - any difference?
---

I recently bought a second hand [Lenovo ThinkCentre M715q 2nd gen](https://psref.lenovo.com/syspool/Sys/PDF/ThinkCentre/ThinkCentre_M715_Tiny_2nd_Gen/ThinkCentre_M715_Tiny_2nd_Gen_Spec.pdf)
for about 850 SEK ($85). It has an [AMD Ryzen 3 PRO 2200GE](https://www.techpowerup.com/cpu-specs/ryzen-3-pro-2200ge.c2937) CPU and
came with 8 GiB DDR4 SODIMM at 2666 MT/s. (Which sadly, costs like 750 SEK ($75) new nowadays.) The plan is to replace one of my aging
Intel NUC as a server, and 8 GiB is a little low, so I did dig in my stash of various computer electronics to find
another 8 GiB DDR4 SODIMM, since there are two memory slots in this little machine.

A found more different kinds of memories that I recalled that I had, so I decided to do some benchmarking regarding one vs two
channels and 2400 MT/s vs 2666 MT/s. Using two memories are like double the theoretical memory bandwidth, so that should be
measureable, and going from 2400 MT/s to 2666 MT/s is only a ~11% increase in bandwidth, so might not be noticed.
I'm sure that there are plenty of benchmarks with the usual benchmark tools and games for this kind of questions out there,
but I'm more interesting in use cases like compiling and compression. Ok, I won't compile much stuff on this machine,
but anyway that is a measure that I care about.

So I went for [kcbench](https://gitlab.com/knurd42/kcbench) which compiles Linux kernel as a benchmark and just measuring time of zstd compressing [linux-7.2.11](https://cdn.kernel.org/pub/linux/kernel/v7.x/linux-7.2.11.tar.xz) source code. (time on second round.)

| Manufacturer | Part Number      | Speed MT/s | Size GB | Manufacturer | Part Number      | Speed MT/s | Size GB | kcbench result (-j 4) s | zstd result |
|--------------|------------------|------------|---------|--------------|------------------|------------|---------|------------------------|-------------|
| Hynix        | HMA81GS6AFR8N-UH | 2400       | 8       | Samsung      | M471A1K43CB1-CRC | 2400       | 8       | 489.51s                | 5.364s      |
| Samsung      | M471A1K43CB1-CRC | 2400       | 8       | -            | -                | -          | -       | 509.02s                | 5.372s      |
| Micron       | MM4SO-04GDIM     | 2666       | 4       | Micron       | MM4SO-04GDIM     | 2666       | 4       | 499.40s                | 5.353s      |
| Hynix        | HMA81GS6CJR8N-VK | 2666       | 8       | Micron       | 8ATF1G64HZ-2G6E1 | 2666       | 8       | 490.77                 | 5.308s      |

When making the table, I realized that I forgot to run with only one 8 GiB 2666 MT/s memory. But I think we see a clear trend. `zstd` is clearly
CPU bound. Speed nor number of channels matter. But kernel compilation there is a measureable difference between the best dual 2400 MT/s memories and
single 2400 MT/S, 489.51s vs 509.02s, a decrease of close to 4%.

And when compiling the kernel with only four parallel threads, 8 GiB RAM or 16 GiB RAM won't matter. The AMD Ryzen 3 PRO 2200GE has only
four cores and four threads, therefore trying to do more than four compilations in parallel will just add context switches.

While doing benchmarks on the newly bought ThinkCentre, I got inspired and did the same benchmarks on some of my other computers:

| Form factor            | CPU                    | Cores/Threads | RAM GiB  | Channels | Speed MT/s | TDP w | kcbench result s             | kcbench, normalized |
|------------------------|------------------------|---------------|----------|----------|------------|-------|------------------------------|---------------------|
| Desktop                | AMD Ryzen 5 3600       | 6/12          | DDR4 32  | 2        | 2133       | 65    | 207.78 (-j 6)/164.26 (-j 12) | 164.26              |
| Lenovo ThinkCenter SFF | AMD Ryzen 3 PRO 2200GE | 4/4           | DDR4 16  | 2        | 2400       | 35    | 489.51 (-j 4)/-              | 263.58              |
| Lenovo ThinkCentre SFF | Intel Core i5-7400T    | 4/4           | DDR4 32  | 2        | 2400       | 35    | 492.45 (-j 4)/-              | 265.16              |
| HP EliteDesk SFF       | Intel Core i5-8500T    | 6/6           | DDR4 16  | 2        | 2667       | 35    | 337.92 (-j 6)/-              | 181.95              |
| Dell XPS 15 (Laptop)   | Intel Core i7-6700HQ   | 4/8           | DDR4 32  | 2        | 2133       | 45?   | 514.57 (-j 4)/424.98s (-j8)  | 294.21              |
| Dell XPS 13 (Laptop)   | Intel Core i7-7500U    | 4/4           | LPDDR3 8 | 2        | 1867       | 15    | 782.06 (-j 4)/-              | 180.47              |


On the laptops turbo is disabled, and both are running on AC power. The XPS 13 has clearly not got its cooling dimensioned for kernel builds, it got loud and pretty
hot to hold, while the XPS 15 was doing way better. A few conclusions are:
  * AMD Ryzen 5 3600 newer technology node is shown - And perhaps better cooling helps.
  * Dell XPS 15 old i7-6700HQ technology node is clearly worst.  However might be cooling limited.
  * Both Lenovo's ThinkCentre are very silent when building kernels, I suspect they are not close to their TDP limit. (Bios setting?)
  * Dell XPS 13 does perform very well considering the low TDP.

| Form factor            | CPU                    | Cores/Threads | RAM GiB  | Channels | Speed MT/s | TDP w |  zstd time | zstd time, normalized |
|------------------------|------------------------|---------------|----------|----------|------------|-------|------------|-----------------------|
| Desktop                | AMD Ryzen 5 3600       | 6/12          | DDR4 32  | 2        | 2133       | 65    |  1.56s     | 1.56s                 |
| Lenovo ThinkCenter SFF | AMD Ryzen 3 PRO 2200GE | 4/4           | DDR4 16  | 2        | 2400       | 35    |  5.14s     | 2.77s                 |
| Lenovo ThinkCentre SFF | Intel Core i5-7400T    | 4/4           | DDR4 32  | 2        | 2400       | 35    |  7.03s     | 3.78s                 |
| HP EliteDesk SFF       | Intel Core i5-8500T    | 6/6           | DDR4 16  | 2        | 2667       | 35    |  6.25s     | 3.36s                 |
| Dell XPS 15 (Laptop)   | Intel Core i7-6700HQ   | 4/8           | DDR4 32  | 2        | 2133       | 45?   |  4.18s     | 2.89s                 |
| Dell XPS 13 (Laptop)   | Intel Core i7-7500U    | 4/4           | LPDDR3 8 | 2        | 1867       | 15    |  5.92s     | 1.37s                 |

Regarding zstd, the two laptops do quite well. Specially the XPS 13 with only 15W TPD headroom.

I'm considering updating my desktop to a Ryzen 5700X, but I've not made up my mind. The laptops, despite being ten years old, are still working good, except
battery life. And.. left ctrl button on the XPS 15. (I have a replacement keyboard, but since most laptops are built starting with the keyboard, I think
more keys have to fail before I do a complete disassembly to replace they keyboard.)

The XPS 13 consumes slightly more than 2W (says powertop) when at 50% brightness. Too bad battery
dies when going beyond 80%. but still that is 1-2h.
