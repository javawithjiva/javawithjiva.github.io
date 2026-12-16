---
title: Why did HotSpot compile my method three times?
description: Run a small Java example and learn to spot tiered compilation, on-stack replacement and retired code in a HotSpot compilation log.
hide:
  - navigation
  - toc
---

# Why did HotSpot compile my method three times? { .jiva-essay }

*JVM performance · Azeem Jiva*

One habit worth bringing from compiler work to application performance is to ask which version of a method you’re timing. With HotSpot, the answer can change halfway through a loop.

Here’s a small way to see that happen. Save this as `Checksum.java` and run it with a HotSpot-based JDK. The example below uses OpenJDK 21.

```java
class Checksum {
    static int checksum(byte[] input) {
        int result = 1;
        for (byte b : input) result = 31 * result + b;
        return result;
    }
    public static void main(String[] args) {
        byte[] input = new byte[256];
        int total = 0;
        for (int i = 0; i < 50_000; i++) {
            input[0] = (byte) i;
            total += checksum(input);
        }
        System.out.println(total);
    }
}
```

The first byte changes on each pass. Adding the results and printing the total gives the calculation an observable effect. The program prints `64314744` on its own. Now ask the VM to print a line for each compilation.

```sh
java -XX:+PrintCompilation Checksum.java
```

The source launcher generates quite a bit of noise. Search the output for `Checksum::checksum`. Here are the relevant lines from one run, with the spacing tightened.

```text
582 1240   3  Checksum::checksum      (38 bytes)
583 1241 % 4  Checksum::checksum @ 10 (38 bytes)
586 1242   4  Checksum::checksum      (38 bytes)
589 1240   3  Checksum::checksum      (38 bytes) made not entrant
```

## Three ways into the same code

Start with the second column. It contains the compilation ID. Three different IDs appear here, and the first one turns up twice.

**1240** is a level 3 compilation. HotSpot’s C1 compiler produces machine code that also collects profiling information. For this method, the loop gives the VM plenty of opportunities to observe the code in action.

**1241** is the interesting line. The percent sign marks an *on-stack replacement*, or OSR, compilation. The `@ 10` is the bytecode index where an invocation already in progress can enter the new code. Imagine a method that runs just once but loops for an hour. Waiting for its next invocation to use faster code would be a long wait.

**1242** is also level 4, but there’s no percent sign. This time the optimizing compiler produced code for a normal entry at the start of the method. The two level 4 compilations solve different problems.

The final line refers back to **1240**. HotSpot has closed that version to new entries. A frame already executing it may still finish. Seeing `made not entrant` here is consistent with a routine replacement of earlier code.

## Change the shape of the work

Try a second run with an array of 25,600 bytes and 500 calls. Both versions visit 12.8 million bytes in total, but one has a hundred times as many method entries. The checksums will differ. Look for a change in the balance between OSR and ordinary compilations.

Your IDs, timings and even the number of compilations can vary. The compiler queue, the JDK build and the machine all matter. The log records code the VM compiled. It can’t tell you how much time was actually spent in each version.

That distinction matters when someone reports that a service is slow for its first few requests. I’d line up the request timeline with compilation activity before deciding how much warm-up to discard. For a short-lived process, the warm-up might be most of the experience.

## Further reading

- [HotSpot tiered compilation and OSR](https://devblogs.microsoft.com/java/how-tiered-compilation-works-in-openjdk/)
- [The Java 21 launcher options](https://docs.oracle.com/en/java/javase/21/docs/specs/man/java.html)
- [OpenJDK’s JMH example on dead code elimination](https://github.com/openjdk/jmh/blob/master/jmh-samples/src/main/java/org/openjdk/jmh/samples/JMHSample_08_DeadCode.java)

[All writing](index.md){ .jiva-return }
