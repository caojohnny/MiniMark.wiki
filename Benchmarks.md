The class Benchmark provides an all-in-one benchmark toolset to measure the execution performance of your code. It isn't a harness or a huge API library - just a class that you can place right into your project and start testing with.

This document describes the design and internal workings of the Benchmark class. I've open sourced it so others can learn from how to benchmark correctly (or more correctly for that matter), to learn performance aspects of the JVM for myself, and to write this document. Maybe not the latter, but fortunately, this document isn't about me getting sappy about writing a 1.300 line class.

# Unlocking the doors

I like to think of walking through something compared to something in real life. In this case, it happens to be a car. So unlocking the doors - taking a quick look inside and learning the in's and outs of the Benchmark class.

### Writing your benchmark

An example is available on the README.md. In case you are too lazy to click two buttons, I'll paste it here.

```java
public class Bench extends Benchmark.Unit {
    private final List<Object> list = new ArrayList<>();
    private Object add;

    public Bench() {
        setup = () -> {
            list.add(new Object());
            add = new Object();
        };
        teardown = () -> list.clear();
    }

    public static void main(String[] args) {
        Benchmark mark = new Benchmark();
        mark.group("ArrayList Speed").profile(new Bench()).run();
    }

    @Benchmark.Measure public void add() {
        op.op(list.add(add));
    }

    @Benchmark.Measure public Object remove() {
        return internalRemove();
    }

    private Object internalRemove() {
        return list.remove(0);
    }
}
```

At a glance, the code should seem very straightforward. There is a class named `Bench` that `extends Benchmark.Unit`. Probably the test unit. We have two fields that are being measured in the methods marked with `@Benchmark.Measure`. The constructor sets the setup and teardown procedure for the class.

There are a few catches. First there is a very specific set of rules the class must conform too, mainly it has to be public, non-final, have a default constructor, measure methods must not have args... Apart from the obvious - one thing to note **setup and teardowns do not run corresponding to the amount of times the measurement or warmups are run**. In fact, this is run every time a method succeeds after doing a certain calculated amount of iterations. I will explain this later on. But for now, just know that this works.

### Starting your car/benchmark

``` java
Benchmark mark = new Benchmark();
mark.group("ArrayList Speed").profile(new Bench()).run();
```

Main method - not that complex really. Create a new `Benchmark`, create a new group for our test unit and run it. First, you MUST create a new group. This allows for the flexibility to add multiple units in different classes to the test. Calling `group(...)` again will create a new group and add the next `profile(...)` call to the group. `profile(...)` should only be called once per group.

# Gearshifting

Now that we've started our benchmarks, let's take a look at what happens after it is started. Actually, this happens when you are adding benchmarks - a synthetic class is created that extends the benchmark unit, and generates the methods that will test the benchmark. The [class dependencies](https://github.com/AgentTroll/Fastest-Fing-Data-Structure-Java/blob/master/src/test/java/com/gmail/woodyc40/ffdsj/Benchmark.java#L561) are written to their package folders in the working directory.


### Generated code
Here, we come to the primary difference between your benchmarks, and the benchmark class that I have created. All of the code is generated, and there is no inheritance such as passing `Runnable`s to a random method, no need to override a specific test method. Nope. Inheritance has overhead.

This is the typical class run by the forked JVM (described below):

```java
//
// Source code recreated from a .class file by IntelliJ IDEA
// (powered by Fernflower decompiler)
//

package com.gmail.woodyc40.ffdsj;

import com.gmail.woodyc40.ffdsj.BenchmarkTest;
import java.io.DataOutputStream;
import java.math.BigDecimal;
import java.net.Socket;

public class Benchmark_com_gmail_woodyc40_ffdsj_BenchmarkTest_NormalInvoke_implInvoker extends BenchmarkTest {
    public Benchmark_com_gmail_woodyc40_ffdsj_BenchmarkTest_NormalInvoke_implInvoker() {
    }

    public long warmup() {
        int var1 = 0;
        long var2 = System.nanoTime();

        do {
            super.NormalInvoke();
            ++var1;
        } while(var1 < 100000);

        long var4 = System.nanoTime();
        long var6 = var4 - var2;
        return var6 / (long)100000;
    }

    public long measure(int var1) {
        int var2 = 0;
        long var3 = System.nanoTime();

        do {
            super.NormalInvoke();
            ++var2;
        } while(var2 < var1);

        long var5 = System.nanoTime();
        return var5 - var3;
    }

    public void doTest() {
        DataOutputStream var1 = null;
        Socket var2 = null;

        try {
            System.out.println("Starting test com_gmail_woodyc40_ffdsj_BenchmarkTest_NormalInvoke");
            System.out.println();
            System.out.println("Warming up com_gmail_woodyc40_ffdsj_BenchmarkTest_NormalInvoke");
            long var3 = this.warmup();
            System.out.println("Finished warmup for com_gmail_woodyc40_ffdsj_BenchmarkTest_NormalInvoke");
            System.out.println();
            var2 = new Socket("localhost", 5000);
            var1 = new DataOutputStream(var2.getOutputStream());
            System.out.println("Starting profile for com_gmail_woodyc40_ffdsj_BenchmarkTest_NormalInvoke");
            long var5 = this.nanoAccuracy();
            int var7 = this.calcIterations(var3, var5, 0);
            BigDecimal var8 = new BigDecimal(0);
            int var9 = 0;

            do {
                long var10 = 0L;
                boolean var12 = false;
                super.setup.run();

                int var18;
                do {
                    ++var7;
                    if(var7 + var9 >= 500000000) {
                        var7 = 1;
                    }

                    var10 = this.measure(var7);
                    var18 = var7;
                    var7 = this.calcIterations(var10 / (long)var7, var5 = this.nanoAccuracy(), 500000000 - (var9 + var7) - 1);
                } while(var10 <= var5);

                super.teardown.run();
                var8 = var8.add(BigDecimal.valueOf(var10));
                var9 += var18;
            } while(var9 < 500000000);

            super.op = null;
            var1.writeDouble(var8.doubleValue());
            System.out.println("Finished testing of com_gmail_woodyc40_ffdsj_BenchmarkTest_NormalInvoke");
            System.out.println();
            System.out.println("Done test for com_gmail_woodyc40_ffdsj_BenchmarkTest_NormalInvoke");
            System.out.println();
        } catch (Exception var16) {
            var16.printStackTrace();
            if(var1 != null) {
                var1.writeDouble(-1.0D);
            }

            if(var2 != null) {
                var2.close();
            }
        } finally {
            if(var2 != null) {
                var2.close();
            }

        }

    }

    public static void main(String[] var0) {
        Benchmark_com_gmail_woodyc40_ffdsj_BenchmarkTest_NormalInvoke_implInvoker var1 = new Benchmark_com_gmail_woodyc40_ffdsj_BenchmarkTest_NormalInvoke_implInvoker();
        int var2 = 0;
        System.out.println("Settling VM for com_gmail_woodyc40_ffdsj_BenchmarkTest_NormalInvoke");

        for(int var3 = 0; var3 < 5000000; ++var3) {
            var2 += (new Object()).hashCode();
        }

        if(var2 / 2 == 6) {
            System.out.println();
        }

        long var4 = System.currentTimeMillis();

        do {
            var1.warmup();
        } while(System.currentTimeMillis() - var4 < 2000L);

        var1.doTest();
    }
}
```

https://github.com/AgentTroll/Fastest-Fing-Data-Structure-Java/blob/master/src/test/java/com/gmail/woodyc40/ffdsj/Benchmark.java#L374

### Forked

One may wonder, what is done once the classes are generated. They are run, but *in a separate JVM*. Frequently, one would come up with random, fluctuating, and inaccurate numbers for the benchmark. One prime example happened to myself in fact, a year ago, I was benchmarking the performance of invoking methods via the normal Java way, by reflection, and using `sun.reflect`. Of course, while reflection is correctly the slowest, I found that "correcting" my benchmark, I was able to get `sun.reflect` to run faster than Java. Since JIT was unlikely coming in, because I was calling a method that increments an integer, I needed to know more.

https://www.spigotmc.org/members/the_doctor_123.8410/ Found a StackOverflow question relating to this, and it happens to turn out that other tests within the same JVM could be influenced by an earlier test. Or the results will be skewed. Unfortunately, I am not able to procure that question because I seem to be removed from the conversation or I left (doesn't appear anywhere...). So, credits to that particular question for clearing the lot up for me.

Anyways, `Benchmark` works by loading the classes into a different JVM. That way, other tests can't affect each other. I use the same binary to start the process as the one that runs the benchmark. The total running time is piped through a Socket on port 5000, and while insecure, works fine for must purposes.

https://github.com/AgentTroll/Fastest-Fing-Data-Structure-Java/blob/master/src/test/java/com/gmail/woodyc40/ffdsj/Benchmark.java#L607

# Getting on the road

The way the benchmarks are run also separates them for the methodology used by most people handrolling their own benchmarks.

### JVM Settling

Upon starting the new JVM, it must be *settled*. This is mainly a period to allow the JVM to both warm up and allow for disruptive processes such as system scheduling and thread management for compilers and GC to become warm. Essentially, I add the hashcode of new Objects a few thousand times, then execute the warmup for 2 seconds.

https://github.com/AgentTroll/Fastest-Fing-Data-Structure-Java/blob/master/src/test/java/com/gmail/woodyc40/ffdsj/Benchmark.java#L512

### Warming up

While most benchmarks run the warmup straight away, and often don't time the warm up, the warmup in the `Benchmark` class is timed.

https://github.com/AgentTroll/Fastest-Fing-Data-Structure-Java/blob/master/src/test/java/com/gmail/woodyc40/ffdsj/Benchmark.java#L394-L404

Unfortunately, due to the needed accuracy of this method, no setup or teardowns are performed. I may find a way to implement this in the future, but the accuracy of nanoTime simply isn't small enough precision such that I can afford to run it every measurement in the loop, and especially not in the measurement.

### Iteration prediction, nanoTime accuracy metric

Due to the changing measurement times and the fluctuations of accuracy in the system clock, every few cycles, the next times of iterations is calculated. 

https://github.com/AgentTroll/Fastest-Fing-Data-Structure-Java/blob/master/src/test/java/com/gmail/woodyc40/ffdsj/Benchmark.java#L484

Finding the accuracy of the system clock on https://github.com/AgentTroll/Fastest-Fing-Data-Structure-Java/blob/master/src/test/java/com/gmail/woodyc40/ffdsj/Benchmark.java#L748 takes into account both the latency and the granularity of `nanoTime()`. That is - the time taken by just calling the method, and how often the value read from the clock is reflected when nanoTime returns. [Here](http://shipilev.net/blog/2014/nanotrusting-nanotime/) is an excellent blog post by the writer of JMH on that topic. This is a required element because if time taken execute the benchmark is *below the time that the system can even record*, it will result in a constant value. In the early phases of testing the class, I'd often get times around 30 to 40 nanoseconds without error - but don't fool yourself, this is measuring System's nanoTime method, not the benchmark. Therefore, always measure the time outside of the loop.

Essentially, this ensures that a sufficient time is run by the test method such that the system timer can record it, and that the iterations remain in as small batches as well. The implementation of the determining method, as well as the notes on how and why it has been implemented that way can be found here:

https://github.com/AgentTroll/Fastest-Fing-Data-Structure-Java/blob/master/src/test/java/com/gmail/woodyc40/ffdsj/Benchmark.java#L769

### `StatefulOp`

If you have ever used JMH before, this class is the equivalent of it.

https://github.com/AgentTroll/Fastest-Fing-Data-Structure-Java/blob/master/src/test/java/com/gmail/woodyc40/ffdsj/Benchmark.java#L638-L727

From the testing that I have done so far, it is robust, low impact, and works well in a single threaded benchmark. In order to avoid the JIT compiler from removing useless code, such as those that don't do anything within a benchmark loop (especially), the state of the program need a small chance to be changed.

While seemingly a trivial task, the JIT compiler is very, very smart. At the same time, the state of the program should not be changed very often, as that will pollute the cache and require too many read and writes. Rather, `if` checks can be simplified almost to single assembly instructions and impact performance very little. It is a matter of avoiding the need to change the state of the program, only providing the *possibility* that it will.

Checks that are not possible are more likely to be removed by the compiler. Therefore, it needs to be ensured that it is incredibly unlikely for a certain check to occur in order to change the state of the program. The class itself has many implementation notes and explanations which are out of the general scope of the benchmark, read for more information.

### System info comes too

At the end of every benchmark, there are easy dashes you can see where you just copy the benchmark data, and the system information. I am too lazy to paste the how to read portion of the README.md, so you can check that out yourself. System information is important for many things: if someone wants to confirm your results, they might want to get an idea of what hardware runs at what average time, if someone wants to duplicate the same test and make sure you didn't do something wrong to get the time, etc... 

Here's a sample:

```
Running Linux version 3.2.0-4-amd64 arch amd64
Java version 1.8.0_40 JVM Oracle Corporation
Java flags: -Didea.launcher.port=7533 -Didea.launcher.bin.path=/home/agenttroll/idea/bin -Dfile.encoding=UTF-8
Memory total 16810151936 bytes, usable 15470944256 bytes
VM memory free 192317792 bytes, max 3736076288 bytes, total 253231104 bytes
CPUs (4):
  Intel(R) Core(TM) i3-3240 CPU @ 3.40GHz
  Intel(R) Core(TM) i3-3240 CPU @ 3.40GHz
  Intel(R) Core(TM) i3-3240 CPU @ 3.40GHz
  Intel(R) Core(TM) i3-3240 CPU @ 3.40GHz
Disks (3):
  / cap 566741975040 bytes, usable 527316275200 bytes
  / cap 566741975040 bytes, usable 527316275200 bytes
  rpc_pipefs cap 0 bytes, usable 0 bytes
PSUs (0):
```

Quick pointer: there usually aren't 4 physical CPU's in a system, look up the CPU name and check to make sure they aren't threads or physical *cores*.

https://github.com/AgentTroll/Fastest-Fing-Data-Structure-Java/blob/master/src/test/java/com/gmail/woodyc40/ffdsj/Benchmark.java#L278

# Implementation notes

I've picked up a few things here and there while creating this class, here is some technical details about implementing it.

### Warmup

The warmup is specifically time consuming because JVM starting still needs to settle the CPU and gradually ensures the JVM is in ready-mode and warm before the test starts. It also needs to cause the JIT to run, and GC all of the garbage generated by the warmup before the test starts.

When decompiled, the code should look like this:

```java
// Settling
int var2 = 0;
System.out.println("Settling VM for com_gmail_woodyc40_ffdsj_BenchmarkTest_NormalInvoke");

for(int var3 = 0; var3 < 5000000; ++var3) {
    var2 += (new Object()).hashCode();
}

if(var2 / 2 == 6) {
    System.out.println();
}

long var4 = System.currentTimeMillis();
do {
    var1.warmup();
} while(System.currentTimeMillis() - var4 < 2000L);

// Actual test warmup
public long warmup() {
    int var1 = 0;
    long var2 = System.nanoTime();

    do {
        super.NormalInvoke();
        ++var1;
    } while(var1 < 100000);

    long var4 = System.nanoTime();
    long var6 = var4 - var2;
    return var6 / (long)100000;
}
```

In the settling snippet, there are two primary things going on: loop a few thousand times, adding the hashcode of an object to a single integer, and, call the warmup method until 2 seconds has elapsed. I find that the `hashCode` of the object is a fast, and simple way to get a random number. This is just to provide some work and garbage for the JVM. The second portion will ensure that the JVM will do something for 2 seconds in order to provide time to settle. And what better task to do than the warmup and provide extra kick to the JIT to compile already.

In the warmup method, it is mostly straightforward. Start a timer, YOLO it all the way through the warmup iterations (100.000 of them in fact). Return the time/op. This time need not be accurate. It's just an idea, most likely larger than the measurement time, to provide the calculation formula something to start the test off with. The iterations calculated are adjusted throughout the test.

### The test

The implementation of this method, although seemingly random, took hours to correct. Luckily, through the complete stupidity of Windows 7, I was able to find a small bug that didn't show up on either the MacBook Pro or my Debian box. The virtues of platform-independent programming.

```java
// Measure the rep time
public long measure(int var1) {
     int var2 = 0;
     long var3 = System.nanoTime();

    do {
        super.NormalInvoke();
        ++var2;
    } while(var2 < var1);

    long var5 = System.nanoTime();
    return var5 - var3;
}

// Measurement loop
do {
    long var10 = 0L;
    boolean var12 = false; // wtf is this? I didn't put that there.
    super.setup.run();

    int var18;
    do {
        ++var7;
        if(var7 + var9 >= 500000000) {
            var7 = 1;
        }

        var10 = this.measure(var7);
        var18 = var7;
        var7 = this.calcIterations(var10 / (long)var7, var5 = this.nanoAccuracy(), 500000000 - (var9 + var7) - 1);
    } while(var10 <= var5);

    super.teardown.run();
    var8 = var8.add(BigDecimal.valueOf(var10));
    var9 += var18;
} while(var9 < 500000000);
```

The measurement method looks very similar to the warmup method - and it is almost exactly the same thing. Just doesn't return the time/op, but returns the total time. I may change this later to refactor the code.

The main iteration loop - this is all of the guts of the benchmark in one place. I actually devised this in my spare time at the July 4 Seafair on Seattle. The outermost loops just runs it until the method is iterated over the iterations required. The inner loop checks to ensure *that the total time is greater than the accuracy of nanoTime*. The reason that is italicized is because measurements under the required accuracy can't to be recorded by the system timer. The time it takes for the method to complete is less than the time it takes for nanoTime to return, making the result *equal to the time it takes to run nanoTime(), not to run the method*.

All the loop does is increment the reps (this was remnant from an older version, when the reps weren't recalculated every time the time check loop ended. There is also a safeguard against running it too many times, however, in the event that the method can't complete in the nanoTime accuracy, and there can only be one iteration left, you might get stuck in the loop. Then, the time is measured using the `measure` method. Assign an outside variable to the iterations completed, and calculated the next round of iterations.

Additionally, this was unintentionally made to avoid JIT compilation effect scope. By reducing the number of iterations made while straight timing (ie loop broken into small sections), if the JIT runs on one particular set of iterations, the rest will be unaffected. Similarly, because the entry point is through a single method that is executed many times, JIT compilation on the main loop will most likely not affect the benchmark results.

The outside iterations is appended to the count of iterations done, and the time is added to the total. The teardown is run and the loop continues.

### StatefulOp

This class was a challenge to test and create. Of the problems, there were 2 primary ones:

* How can we make it fast
* How can we trick the JIT

The first problem - there are many different ways to trick the JIT, but not all of them have a very small footprint. The second - there aren't many of these that rely on events that can possibly occur. As JIT logic become smarter and smarter everyday, it could be best to disable the compiler altogether. Unfortunately that would not be a realistic representation of real world environments.

JIT works by predicting how the code can be [executed faster](https://wikis.oracle.com/display/HotSpotInternals/PerformanceTechniques), and replaces or removes the code entirely. In order to cheat this, StatefulOp makes a particular operation *have the potential to change the application state*. Not only that, but the state must also *have the potential to use that state later on*. To solve the performance problems, I work off of the JIT compiler - inlining and intrinsics, and checking a property before changing the state. The gives us the potential factor, as well as getting away with not doing it most of the time.

As for changing the state - here, I'll just paste it:

```java
private int prng(int seed) {
    return Math.abs((int) (System.currentTimeMillis()) - (0x61732 & seed)) / new Object().hashCode();
}
```

and the `op` method typical implementation:

```java
public void op(int i) {
    if (i == Integer.MAX_VALUE && i == random) {
        random = prng(random);
    }
}
```

To improve the performance, this `if` check is very optimised. It can be optimised even further, but that was a small mistake on my part.

* `Integer.MAX_VALUE` is a constant. It will be inlined.
* `op` called sufficiently enough will be inlined inside of the loop
* It is not likely for the integer to be at max value unless it is a returned constant
* Further, random is extremely unlikely to be at MAX_VALUE even if it wanted to be
* It is possible. The JIT can't optimize it unless you are returning the same value again and again, which is either a very smart or very stupid benchmark

Here is the implementation of PRNG:

* Uses currentTimeMillis. Decently fast, JIT won't try to predict that
* Provided number. This is going to be the last value, which will ensure the reading of the field, preventing JIT optimization
* the hashCode must be a decimal (not possible) or negative (unlikely) in order for it to be an arbitrarily large number such as the MAX_VALUE in an opcheck

One must be very careful to use a similar implementation for all of the methods to prevent performance imbalances.

# Things that need to be worked on

This class isn't perfect, there will be mistakes, and it is not peer reviewed. Don't rely only on this class for your data.

# Conclusion

Basically, I've described the implementation and features, as well as drawbacks and future ideas for the Benchmark class. It is a robust, [close to] correct, and simple to use. A tool is only as good as it's user. Make sure to avoid dead code with `StatefulOp`, do only your benchmark in the benchmark method, etc... And remember, don't forget to find benchmarking literature if you want to find out more.

If I wanted you to take anything away from this post, there are a few of them:

* Benchmarking is hard. Making benchmark test harnesses is even harder
* Never record the benchmark inside the loop. Measure the loop total time and divide by iterations
* Don't omit the system information
* Test on multiple platforms
* Don't add rounded numbers
* `nanoTime` takes time
* Dodging the JIT is difficult

And for me personally:

* Refactor both the warmup and measure methods into the same method
* change StatefulOp to use possible constructs on all methods
* use the same constant in `op`
* remove adding to the iterations in the inner loop
* add check to ensure it doesn't get stuck
* multithreaded benchmarks
* compiler hints
* print status
* make the reps more consistent
* discard times with outlying times (?) or when the [GC or JIT is running](https://docs.oracle.com/javase/8/docs/api/java/lang/management/package-frame.html)