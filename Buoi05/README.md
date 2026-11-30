# Xác định input/output
```
Input: một mảng số nguyên nums 
Output:mảng đó khi sắp xếp từ nhỏ đến lớn.

```

# Xác định giải thuật
```
- Tìm số nhỏ nhất trong cả mảng, đổi chỗ với phần tử ở vị trí 0.
- Tìm số nhỏ nhất trong phần còn lại (từ vị trí 1), đổi chỗ với phần tử ở vị trí 1.
- Cứ thế lặp lại cho đến khi hết mảng.
```

# Viết mã giả
```
SelectionSort(A):
    cho i từ 0 đến n - 2:
        min = i                        // min là VỊ TRÍ của số nhỏ nhất
        cho j từ i + 1 đến n - 1:
            nếu A[j] < A[min] thì min = j
        nếu min khác i thì
            đổi chỗ A[i] và A[min]
```
# Viết demo cho 1 array ít nhất 5 phần tử.
```
Ban đầu: [3, -2, 5, 0, -5]
i = 0	Số nhỏ nhất của cả mảng là -5, đổi chỗ với 3	[-5 | -2, 5, 0, 3]
i = 1	Số nhỏ nhất từ vị trí 1 là -2, đã đúng chỗ nên không đổi	[-5, -2 | 5, 0, 3]
i = 2	Số nhỏ nhất từ vị trí 2 là 0, đổi chỗ với 5	[-5, -2, 0 | 5, 3]
i = 3	Số nhỏ nhất từ vị trí 3 là 3, đổi chỗ với 5	[-5, -2, 0, 3 | 5]
```
# Viết mã chạy được chương trình
```
for (int i = 0; i < a.Length - 1; i++)
{
    int min = i;                          nhất

    for (int j = i + 1; j < a.Length; j++)
        if (a[j] < a[min])
            min = j;

    if (min != i)                       
    {
        int temp = a[i];
        a[i] = a[min];
        a[min] = temp;
    }
}
```
