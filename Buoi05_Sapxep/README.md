## Xác định input/output
Input : Một mảng số nguyên nums gồm n phần tử
Output : Mảng nums đã được sắp xếp theo thứ tự tăng dần.
---
## Xác định giải thuật
Sắp xếp chọn (Selection Sort).
- Chia mảng thành 2 phần: phần bên trái đã sắp xếp (ban đầu rỗng) và phần bên phải chưa sắp xếp (ban đầu là toàn bộ mảng).
- Ở mỗi bước thứ i, duyệt qua toàn bộ phần chưa sắp xếp để tìm vị trí của phần tử nhỏ nhất.
- Đổi chỗ phần tử nhỏ nhất đó với phần tử đầu tiên của phần chưa sắp xếp .
- Lặp lại quá trình trên cho đến phần tử áp chót , khi đó phần tử cuối cùng tự động nằm đúng vị trí.
---
## Viết mã giả
hàm selectionsort(mảng a):
    n = độ_dài(a)

    với i chạy từ 0 đến (n - 2):
        vị_trí_nhỏ_nhất = i

        // tìm phần tử nhỏ nhất trong đoạn từ i + 1 đến n - 1
        với j chạy từ (i + 1) đến (n - 1):
            nếu a[j] < a[vị_trí_nhỏ_nhất] thì
                vị_trí_nhỏ_nhất = j

        // đưa phần tử nhỏ nhất tìm được về vị trí i
        nếu vị_trí_nhỏ_nhất != i thì
            hoán_đổi(a[i], a[vị_trí_nhỏ_nhất])

    trả về a
---
## Viết demo cho 1 array ít nhất 5 phần tử.
input A = [29, 10, 14, 37, 13] (n = 5).
chạy vòng for 
i=0:[10 | 29, 14, 37, 13]
i=1:[10, 13 | 14, 37, 29]
i=2 : [10, 13, 14 | 37, 29]
i=3: [10, 13, 14, 29 | 37]
Kết quả cuối :[10, 13, 14, 29, 37]
---
## Viết mã chạy được chương trình
using System;

class Program
{
    static void Main()
    {
        int[] a = { 29, 10, 14, 37, 13 };
        int n = a.Length;

        for (int i = 0; i < n - 1; i++)
        {
            int min = i;
            for (int j = i + 1; j < n; j++)
                if (a[j] < a[min]) min = j;

            (a[i], a[min]) = (a[min], a[i]);
        }

        Console.WriteLine(string.Join(" ", a));
    }
}
---
