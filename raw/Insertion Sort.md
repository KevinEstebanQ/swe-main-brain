[[Sorting Algorithms]] | [[Java]]

> [!NOTE]
> - should always start at index 1, a 1 element array (Array[0]) is a sorted array by itself
> - Sorting happens between 2 elements next to each other, not like Selection sort which check between multiple indexes, rather we check if the element behind us greater and swap places


2. ```
	public static int[] insertionSort(int[] Array, sortingInformation info){
	
	        //A[1] is the first unsorted element onf a list with length > 1
	        //A single element list is always sorted
	        
	    for (int i = 1; i < Array.length; i++) {
	        
	        info.loops++;
	        
	        //index to swap with previous element on the array if A[i] < A[i-1]
	        //index initialized at the next unsorted element on each loop
	        
	        int j = i;
	        
        //j shouldn't go below 0 as it is an array index
        //check for difference, make the swap to previous element if
        // current is greater
        //move index down once to check with the new previous index
        
        
        while(j > 0 && Array[j] < Array[j - 1]) {
            info.comparisons++;
            info.loops++;
            swap(Array, j, j - 1, info);
            j--;
        }
    }    return Array;
}

2. If an array has N elements, the outer loop executes N - 1 times. For each outer loop execution, the inner loop may need to examine all elements in the sorted part. Thus, the inner loop executes on average $N/2$  sot the total number of comparisons is proportional to $(N - 1) * (N/2) = N^2$
3. 