[[Sorting Algorithms]] | [[Java]]
1. is a sorting algorithm that repeatedly partitions the input into low and high parts (each part unsorted), and then recursively sorts each part. To partition, quicksort chooses a pivot to divide the data into low and high parts. The pivot can be any value within the array being sorted and is commonly the middle element's value. Ex: For the array [4, 34, 10, 25, 1], the middle element is located at index 2 (the middle of indices 0 and 4) and has a value of 10.
2. ```java
   void quicksort(int[] numbers, int lowIndex, int highIndex) {
   if (highIndex <= lowIndex) {
      return;
   }

   int lowEndIndex = partition(numbers, lowIndex, highIndex);
   quicksort(numbers, lowIndex, lowEndIndex);
   quicksort(numbers, lowEndIndex + 1, highIndex);
}
 ```
 ```java
 int partition(int[] numbers, int lowIndex, int highIndex) {
   // Pick middle element as the pivot
   int midpoint = lowIndex + (highIndex - lowIndex) / 2;
   int pivot = numbers[midpoint];

   boolean done = false;
   while (!done) {
      while (numbers[lowIndex] < pivot) {
         lowIndex++;
      }
      while (pivot < numbers[highIndex]) {
         highIndex--;
      }
 
      // If lowIndex and highIndex have met or crossed each
      // other, then partitioning is done
      if (lowIndex >= highIndex) {
         done = true;
      }
      else {
         // Swap numbers[lowIndex] and numbers[highIndex]
         int temp = numbers[lowIndex];
         numbers[lowIndex] = numbers[highIndex];
         numbers[highIndex] = temp;
       
         // Update lowIndex and highIndex
         lowIndex++;
         highIndex--;
      }
   }
   return highIndex;
}
 ```

2. 