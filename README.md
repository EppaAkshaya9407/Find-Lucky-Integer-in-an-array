# Find-Lucky-Integer-in-an-array
from collections import Counter
arr = list(map(int, input("Enter array elements: ").split()))
freq = Counter(arr)
ans = -1
for num in freq:
    if num == freq[num]:
        ans = max(ans, num)
print(ans)
