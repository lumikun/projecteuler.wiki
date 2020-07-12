## Solution 1.
```C
    int ans = 0;
    for (int i = 0; i < 1000; i++ )
        ans += i % 3 == 0 || i % 5 == 0 ? i : 0;
```