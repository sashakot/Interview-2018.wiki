- [x] Given an array whose elements are sorted, return the index of a the first occurrence of a specific integer. Do this in sub-linear time. I.e. do not just go through each element searching for that element.

``` C
Binary search. O(log(n))
```

- [x] You are given an array [a1 To an] and we have to construct another array [b1 To bn] where bi = a1*a2*…*an/ai. you are allowed to use only constant space and the time complexity is O(n). No divisions are allowed.
- [x] There is an array A[N] of N numbers. You have to compose an array Output[N] such that Output[i] will be equal to multiplication of all the elements of A[N] except A[i]. For example Output[0] will be multiplication of A[1] to A[N-1] and Output[1] will be multiplication of A[0] and from A[2] to A[N-1]. Solve it without division operator and in O(n).

``` C

We will run twice over array b. In the the first run b[i] = a[0] * a[1] * .... * a[n-1]. b[0] = 1.
In the second run, we iterate a and b in opposite direction and compute  multiplication a[n-1] * a[n-2] * ... a [i+1].
The result is multiplication of current value in the b[i] and "reverse" multiplication 

void foo(int *a, int *b, size_t s)
{
    int i = 0;
    long  tmp;

    // Check input

    b[0] = 1;
    tmp = 1; 

    for (i = 0; i < size - 1; ++i) {
         tmp *= a[i];
         b[i + 1] = tmp;  
    }
    tmp = a[size - 1];   
    for (i = size - 1; i >0; i--) {
        tmp *= a[i];
        b[i-1] *= tmp;
    }
}

```

- [x] :point_down: How to find all pairs of elements in an integer array, whose sum is equal to a given number?

``` C
Sorting approach

void foo(const int *arr, size_t n, int S)
{
    int l = 0, r = n - 1;
    int tmp;
    quicksort(arr, n);

    while(l < r) {
        tmp = arr[l] + arr[l];
        if (tmp == S) {   // What about duplications ? 
           printf("%d , %d\n", l,r);
           l++;
        }  else if (tmp < S) then {
           l++; 
        } else {
           r--;
        }
    }
}
```