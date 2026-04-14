[[Sorting Algorithms]] | [[Java]]

```java
public static int[] SelectionSort(int[] A, sortingInformation info){  
    for (int i = 0; i < A.length ; i++){  
        info.loops++;  
        int minIndex = i;  
  
        for (int j = i + 1; j < A.length; j++){  
  
            info.loops++;  
            if(A[minIndex] > A[j]) { minIndex = j;  
                info.comparisons++;  
            }  
        }  
        swap(A, i, minIndex, info);  
    }  
    return A;  
}
```