---
title: Would I give the GPU a second job?
description: Azeem Jiva revisits a GPU-assisted garbage collection design filed in 2008 and works through a budget for moving heap information.
hide:
  - navigation
  - toc
---

# Would I give the GPU a second job? { .jiva-essay }

*Garbage collection · Azeem Jiva*

In 2008, Gary Frost and I were named as inventors on a [patent application for GPU-assisted garbage collection](https://patents.google.com/patent/US8301672B2/en). Revisiting it today, the first question I’d ask is surprisingly mundane. How many bytes have to cross the boundary between processors?

There’s a second question hiding behind it. What happens to the heap while those bytes are in flight?

## Send a description of the heap

One approach in the patent has the CPU send a log describing heap activity to another processor. A GPU can use that log to update its own representation of the heap, work out what can be reclaimed and send back a second log. The CPU applies the changes to the real heap.

The attraction is that the GPU can work on a compact representation while the objects stay where the application put them. The catch is that maintaining that representation costs time on both processors.

## A five-millisecond budget

Take a deliberately simplified example. Suppose a batch contains one million records, each 16 bytes long. Assume an effective transfer rate of 8 GB/s in each direction and a return log one quarter the size of the first. For now, nothing overlaps.

| Step | Bytes moved | Transfer time |
| --- | ---: | ---: |
| Send allocation records | 16 MB | 2.0 ms |
| Return proposed changes | 4 MB | 0.5 ms |
| Total | 20 MB | 2.5 ms |

Those are illustrative numbers in decimal units. They’re easy to check on paper. At 8 GB/s the link moves 8 MB every millisecond.

If the CPU can finish the same job in 5 ms, the GPU design has less than 2.5 ms left to beat it. That has to cover building the log, launching the work, processing it, synchronizing and applying the result. Even an infinitely fast GPU kernel would leave half the original time on the table.

On hardware with shared memory, I’d replace the transfer estimate with measurements of bandwidth contention and synchronization. Two processors reading the same memory can still slow each other down.

## The object that came back to life

Imagine that the GPU has a snapshot in which the last recorded reference to an object has disappeared. An application thread still holds a reference in a register and stores it into a live object while collection is running. Is the proposed reclamation safe?

A collector needs a precise account of roots and a way to handle mutations that occur while it’s working. A log of addresses and sizes alone can’t establish reachability. A concurrent design has to specify what the collector observes, which writes it records and how the CPU validates the result before reusing memory.

## The experiment I’d run first

I’d start by recording just the size and frequency of the logs. Then I’d replay those batches through a round trip with an empty GPU kernel. That gives a useful lower bound for a particular implementation before spending time tuning the collector.

Next, I’d compare a real implementation with a CPU baseline under the same allocation rate and live-set size. I’d report CPU time, application throughput and the slowest one percent of request latencies separately. A design could free up CPU time and still make those requests slower.

The number I’d want beside every GPU timing is the cost of keeping both processors in agreement about a changing heap.

## Further reading

- [US 8,301,672 · GPU-assisted garbage collection](https://patents.google.com/patent/US8301672B2/en), filed in 2008 and granted in 2012
- [NVIDIA’s guidance on host and device memory transfers](https://docs.nvidia.com/cuda/cuda-c-best-practices-guide/index.html#data-transfer-between-host-and-device)

[All writing](index.md){ .jiva-return }
