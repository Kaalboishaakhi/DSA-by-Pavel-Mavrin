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

$$f(n) \in O(g(n)) \implies \exists\, c > 0,\; \exists\, n_0 \in \mathbb{N} \text{ such that } f(n) \le c \cdot g(n) \quad \forall n \ge n_0$$

$$f(n) \in \Omega(g(n)) \implies \exists\, c > 0,\; \exists\, n_0 \in \mathbb{N} \text{ such that } f(n) \ge c \cdot g(n) \quad \forall n \ge n_0$$

```python
i = 0
while i * i < n:
	i++
```

In this code, the time complexity can be calculated by:
i*i > n => i > $\sqrt n$ => O($\sqrt n$)


```python
i = 1
while i < n:
	i *= 2
```

In this code the time complexity is given by:
After *k* iterations, i = $2^k$ => $2^k \ge n$ => $k \ge \log_2(k)$
Thus, $O(\log_2(n)) \approx O(\log(n))$

For recursion, it's by intuition $O(2^n)$

### Insertion Sort

Best Case - O(n)
Worst Case - $O(n^2)$

### Merge Sort

```
merge(a, b){
	n = len(a)
	m = len(b)

	i = j = k = 0

	while (i < n or j < m) {
		if((b == m) or (i < n or a[i] < b[j])) {
			c[k++] = a[i++]
		}
		else {
			c[k++] = b[j++]
		}
	}
}
return c

```


Time Complexity:
Best Case - O(n)
Worst Case - O(n log n)










