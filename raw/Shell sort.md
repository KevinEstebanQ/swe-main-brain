[[Java]] | [[Sorting Algorithms]] | [[Insertion Sort]]

[Desc]: sorting algorithm that treats the input as a collection of interleaved arrays, and sorts each array individually with a variant of the [[Insertion Sort]] algorithm

1. ```java
   void insertionSortInterleaved(int[] numbers, int startIndex, int gap) {
   for (int i = startIndex + gap; i < numbers.length; i += gap) {
      int j = i;
      while (j - gap >= startIndex && numbers[j] < numbers[j - gap]) {
         int temp = numbers[j];
         numbers[j] = numbers[j - gap];
         numbers[j - gap] = temp;
         j -= gap;
      }
   }
}
   ```
   ![[Pasted image 20251121145510.png]]

2. calling **insertionSortInterleaved(Array, 1, 3)** will individually sort Array[], starting with index 1 and selecting and index every 3 elements, hence the chosen gap, instead of **advancing i with ++ we do += gap, signaling that we are moving to the next element after the gap** this is done to not create copies of the array.
3. to finally sort the complete array we would want the array, start at index 0, with an element gap of 1, **insertionSortInterleaved(array, 0, 1)**
4. Shell Sort:```
   ```
   void shellSort(int[] numbers, int[] gapValues) {
   for (int g = 0; g < gapValues.length; g++) {
      for (int i = 0; i < gapValues[g]; i++) {
         insertionSortInterleaved(numbers, i, gapValues[g]);
      }
   }
}

| GapValues | [5,3,1] |
| --------- | ------- |
| GapValue  | 1       |
| i         | 1       |
here **insertionSortInterleaved** would be called **GapValue[i] times**,

6. Shell sort begins by picking an arbitrary collection of gap values. For each gap value K, K calls are made to the insertion sort variant method to sort K interleaved arrays. Shell sort ends with a final gap value of 1, to finish with the regular insertion sort. Shell sort tends to perform well when choosing gap values in descending order. A common option is to choose powers of 2 minus 1, in descending order. Ex: For an array with 100 elements, gap values would be 63, 31, 15, 7, 3, and 1. This gap selection technique results in shell sort's time complexity being no worse than $O(N^ (3/2))$
7. 
8. 
9. 
