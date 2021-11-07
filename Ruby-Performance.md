1. In Ruby 2.1 and 2.2, 50% of the execution time is spent in the garbage collector.  
2. Print the process's Resident Set Size: 
   
```ruby
puts "%dM" % `ps -o rss= -p #{Process.pid}`.to_i 
```

3. Look through the code and think how much memory each line and function call takes. If there is any memory copying, extra memory allocation or any memory inefficient operation, rewrite the code.
4. When you are sure that the code spends a reasonable time in GC, look further to locate algorithmic complexity or other sources of poor performance.
5. 80% of performance improvements come from memory optimization. Optimize memory first.
6. A memory optimized program has the same performance in any modern Ruby versions.
7. Memory consumption can be reduced by line-by-line data processing and avoiding intermediate objects.
8. Once the memory is used optimally, look at the algorithmic complexity of the code.


 