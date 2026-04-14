[[Java]] | [[Programming Languages]]

1. Merge sort is a sorting algorithm that divides an array into two halves, recursively sorts each half, and then merges the sorted halves to produce a sorted array. The recursive partitioning continues until an array of 1 element is reached, as an array of 1 element is already sorted. The algorithm uses three index variables to keep track of the elements to sort for each recursive method call. Two indices, startIndex and endIndex, store the index of the partition's first and last element, respectively. A third index, computed as j = (startIndex + endIndex) / 2, is computed to divide the partition into two halves. Elements from startIndex to j are in the left half, and elements from j + 1 to endIndex are in the right half.
2. ```
   void merge(int[] numbers, int leftFirst, int leftLast, 
   int rightLast) {
   int mergedSize = rightLast - leftFirst + 1;
   int[] mergedNumbers = new int[mergedSize]; 
   int mergePos = 0;
   int leftPos = leftFirst;
   int rightPos = leftLast + 1;
   
   while (leftPos <= leftLast && rightPos <= rightLast) {
      if (numbers[leftPos] <= numbers[rightPos]) {
         mergedNumbers[mergePos] = numbers[leftPos];
         leftPos++;
      }
      else {
         mergedNumbers[mergePos] = numbers[rightPos];
         rightPos++;
      }
      mergePos++;
   }

   while (leftPos <= leftLast) {
      mergedNumbers[mergePos] = numbers[leftPos];
      leftPos++;
      mergePos++;
   }

   while (rightPos <= rightLast) {
      mergedNumbers[mergePos] = numbers[rightPos];
      rightPos++;
      mergePos++;
   }
   for (mergePos = 0; mergePos < mergedSize; mergePos++) {
      numbers[leftFirst + mergePos] = mergedNumbers[mergePos];
   }
}
   ```
   ````

> [!NOTE]
>    1. A temporary array is created for merged numbers. Index variables mergePos, leftPos, and rightPos are initialized to the first element of each corresponding array.
Element 3 in the left partition is compared to element 4 in the right. 3 < 4, so 3 is added to the temporary array. mergePos and leftPos are incremented.
Element comparisons continue until one of the partitions is empty.
The left partition is empty. Remaining elements from the right partition are copied to mergedNumbers. Copied elements are already in sorted order.
Lastly, all elements in mergedNumbers are copied back to the original numbers array.

 2. recursive section
 3. ```
    private static void mergeSort(int[] numbers, int startIndex, int endIndex, SortTracker tracker) {
      if (startIndex < endIndex) {
         // Find the midpoint in the partition
         int mid = (startIndex + endIndex) / 2;

         // Recursively sort left and right partitions
         mergeSort(numbers, startIndex, mid, tracker);
         mergeSort(numbers, mid + 1, endIndex, tracker);
            
         // Merge left and right partition in sorted order
         merge(numbers, startIndex, mid, endIndex, tracker);
      }
   }
- here each time merge sort is called the mid index is calculated, calling with a smaller and smaller array to merge