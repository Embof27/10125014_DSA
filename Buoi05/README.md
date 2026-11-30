# Xác định input/output
```
Input: một mảng số nguyên nums 
Output:mảng đó khi sắp xếp từ nhỏ đến lớn.

```

# Xác định giải thuật
```
Yêu cầu chạy nhanh O(n log n) và dùng ít bộ nhớ nhất. Dùng Heap Sort

Ý tưởng:

Xem mảng như một cây: phần tử ở vị trí i có hai con ở vị trí 2*i+1 và 2*i+2.
Sắp mảng sao cho cha luôn lớn hơn con.Lúc này số lớn nhất nằm ở vị trí 0.
Đổi số lớn nhất (vị trí 0) với phần tử cuối, rồi bỏ phần tử cuối ra .
Cho số mới ở vị trí 0 xuống để heap đúng lại.
Lặp lại cho đến khi xong.
```

# Viết mã giả
```
Heapify(A, size, i):               // cho A[i] heap đúng chỗ
    lặp:
        big = i
        nếu con trái  tồn tại và lớn hơn A[big] thì big = con trái
        nếu con phải tồn tại và lớn hơn A[big] thì big = con phải
        nếu big == i thì dừng
        đổi chỗ A[i] và A[big]
        i = big

HeapSort(A):
    cho i từ n/2 - 1 về 0:         // tạo heap lớn
        Heapify(A, n, i)
    cho end từ n - 1 về 1:         // đưa số lớn nhất về cuối
        đổi chỗ A[0] và A[end]
        Heapify(A, end, 0)
```
# Viết demo cho 1 array ít nhất 5 phần tử.
```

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