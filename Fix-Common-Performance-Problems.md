1. Two of the common reasons for poor performance is extra memory allocation and data structure copying.
2. The other common reasons are execution context copying, memory-heavy iterators, slow type conversions and iterator-unsafe functions.
3. The number of GC calls can be measured by using GC#stat function that returns the number of GC runs.
4. Create a wrapper function that will measure execution time, the number of GC runs and total allocated memory. 

```ruby
require "json"
require "benchmark"

def measure(&block)
  no_gc = (ARGV[0] == "--no-gc")

  if no_gc
    GC.disable
  else
    # collect memory allocated during library loading
    # and our own code before the measurement
    GC.start
  end

  memory_before = `ps -o rss= -p #{Process.pid}`.to_i/1024
  gc_stat_before = GC.stat
  time = Benchmark.realtime do
    yield
  end
  puts ObjectSpace.count_objects
  unless no_gc
    GC.start(full_mark: true, immediate_sweep: true, immediate_mark: false)
  end
  puts ObjectSpace.count_objects
  gc_stat_after = GC.stat
  memory_after = `ps -o rss= -p #{Process.pid}`.to_i/1024

  puts({
    RUBY_VERSION => {
      gc: no_gc ? 'disabled' : 'enabled',
      time: time.round(2),
      gc_count: gc_stat_after[:count] - gc_stat_before[:count],
      memory: "%d MB" % (memory_after - memory_before)
    }
  }.to_json)
end
```
5. Can GC::Profiler be used in Ruby 2.1 ? Is there any drawbacks?
6. Memory measurements with and without GC will differ. We will get the amount of memory allocated by the block that stays allocated after we are done. This number will be used to find memory leaks.
7. Use the wrapper to run unoptimized code several times to obtain accurate measurement. 

## Save Memory

The first step to make application faster is to save memory. Creating and copying something in memory creates work for GC. The best practices to write code that doesn't use too much memory:

### Modify Strings in Place

Most string manipulations can be done in place. Instead of making a changed copy, change the original. Functions for in-place modifications are: gsub!, capitalize!, downcase!, upcase!, delete!, reverse!, slice! etc. Use them as much as possible when the original string is not needed.

Use << instead of += for string concatenation. 

## Modify Arrays and Hashes in Place

Bang functions like map!, select!, reject! and others can be used to modify arrays and hashes in place. Do not create a modified copy of the same array unless really necessary.

## Read Files Line by Line

It takes memory to read the whole file. Instead of:

```ruby
File.read
```

use:

```ruby
File.readlines
```

Read and parse data files line by line as much as possible. 

## Watch for Memory Leaks Caused by Callbacks

Be careful when you create a block or Proc callback. If you store it somewhere, you will also keep references to its execution context. This hurts performance and may even leak memory.


