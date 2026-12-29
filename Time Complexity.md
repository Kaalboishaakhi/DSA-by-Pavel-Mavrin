# Time Complexity

**Time Complexity** is not measured in 'seconds' because different languages and processors have different speeds. It is, however, measured in *number of operations*. And, *number of operations* are defined in a fixed environment called *computational model*.

The most common computational model is the **RAM Model**.
Somehow the simplified version of regular processors.

Time Complexity is always a function of ***input***.

Let's have a pseudocode for the example:
```
input = array[n]
output = Sum of the elements of the array

s = 0
for i in range(0, n-1):
	s += a[i]

print(s)
```

The operations as per line numbers, are:
15 -> 1
16 -> 2n
17 -> 3n
19 -> 1

Thus, T(n) = 2 + 5n
Now, the constant 2 is not much important. And, the number 5 is *not the property of the algorithm, but its realisation*.
Thus, T(n) = n. This is also denoted by O(n)

What does this mean?

$$f(n) \in O(g(n)) \implies \exists\, c > 0,\; \exists\, n_0 \in \mathbb{N} \text{ such that } 0 \le f(n) \le c \cdot g(n) \quad \forall n \ge n_0$$


