[[Programming Languages]] | [[Sorting Algorithms]] | [[Java]]

```
private static void swap(int[] A, int index1, int index2, sortingInformation info){  
    int temp = A[index1];  
    A[index1] = A[index2];  
    A[index2] = temp;  
    info.swaps++;  
}
```
2. ```
   class InventoryItemReversePriceComparer implements Comparator<InventoryItem> {
   public int compare(InventoryItem item1, InventoryItem item2) {
      if (item1.price > item2.price) {
         return -1;
      }
      else if (item1.price < item2.price) {
         return 1;
      }
      return 0;
   }
}
   3. 