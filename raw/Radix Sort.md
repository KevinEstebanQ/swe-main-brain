[[Java]] | [[Programming Languages]]
1. Radix sort is a sorting algorithm designed specifically for integers. The algorithm makes use of a concept called buckets and is a type of bucket sort.
```java
void radixSort(int[] array) {
   // Omitted: Create ArrayList of 10 buckets...

   int digitIndex;
   int maxDigits = radixGetMaxLength(array);
    
   // Start with the least significant digit
   int pow10 = 1;
   for (digitIndex = 0; digitIndex < maxDigits; digitIndex++) {
      for (i = 0; i < array.length; i++) {
         int bucketIndex = Math.abs(array[i] / pow10) % 10;
         buckets.get(bucketIndex).add(array[i]);
      }
      int copyBackIndex = 0;
      for (int i = 0; i < 10; i++) {
         for (j = 0; j < buckets.get(i).size(); j++) {
            array[copyBackIndex] = buckets.get(i).get(j);
            copyBackIndex++;
         }
         buckets.get(i).clear();
      }
      pow10 *= 10;
   }
}
```

2. ```java
   int radixGetLength(int value) {
   if (value == 0) {
      return 1;
   }
      
   int digits = 0;
   while (value != 0) {
      digits++;
      value /= 10;
   }
   return digits;
}
```
```java
// Returns the maximum length, in number of digits, out of all array elements
int radixGetMaxLength(int[] numbers) {
   int maxDigits = 0;
   for (int i = 0; i < numbers.length; i++) {
      int digitCount = radixGetLength(numbers[i]);
      if (digitCount > maxDigits) {
         maxDigits = digitCount;
      }
   }
   return maxDigits;
}
```
   ```

3. using signed interger
```
void radixSort(int[] numbers) {
   // Create 10 buckets
   ArrayList<ArrayList<Integer>> buckets = new ArrayList<ArrayList<Integer>>();
   for (int i = 0; i < 10; i++) {
      buckets.add(new ArrayList<Integer>());
   }
      
   int copyBackIndex = 0;
     
   // Find the max length, in number of digits
   int maxDigits = radixGetMaxLength(numbers);
      
   int pow10 = 1;
   for (int digitIndex = 0; digitIndex < maxDigits; digitIndex++) {
      // Put numbers into buckets
      for (int i = 0; i < numbers.length; i++) {
         int num = numbers[i];
         int bucketIndex = (Math.abs(num) / pow10) % 10;
         buckets.get(bucketIndex).add(num);
      }
         
      // Copy buckets back into numbers array
      copyBackIndex = 0;
      for (int i = 0; i < 10; i++) {
         ArrayList<Integer> bucket = buckets.get(i);
         for (int j = 0; j < bucket.size(); j++) {
            numbers[copyBackIndex] = bucket.get(j);
            copyBackIndex++;
         }
         bucket.clear();
      }
      
      pow10 *= 10;
   }

   // Copy numbers array to negative and non-negative buckets
   ArrayList<Integer> negatives = new ArrayList<Integer>();
   ArrayList<Integer> nonNegatives = new ArrayList<Integer>();
   for (int num : numbers) {
      if (num < 0) {
         negatives.add(num);
      }
      else {
         nonNegatives.add(num);
      }
   }
      
   // Copy sorted content to array - negatives in reverse, then non-negatives
   copyBackIndex = 0;
   for (int i = negatives.size() - 1; i >= 0; i--) {
      numbers[copyBackIndex] = negatives.get(i);
      copyBackIndex++;
   }
   for (int i = 0; i < nonNegatives.size(); i++) {
      numbers[copyBackIndex] = nonNegatives.get(i);
      copyBackIndex++;
   }
}
```