---
title: Sorting Algorithms
type: concept
tags: [algorithms, sorting, java, dsa]
sources: [algorithms-notes]
created: 2026-04-14
updated: 2026-04-14
---

# Sorting Algorithms

From university coursework (Java). See [[topics/algorithms]], [[concepts/graph-algorithms]].

| Algorithm | Best | Average | Worst | Space | Stable |
|-----------|------|---------|-------|-------|--------|
| Selection Sort | O(n²) | O(n²) | O(n²) | O(1) | No |
| Insertion Sort | O(n) | O(n²) | O(n²) | O(1) | Yes |
| Merge Sort | O(n log n) | O(n log n) | O(n log n) | O(n) | Yes |
| Quick Sort | O(n log n) | O(n log n) | O(n²) | O(log n) | No |
| Shell Sort | O(n log n) | O(n^(3/2)) | O(n^(3/2)) | O(1) | No |
| Radix Sort | O(nk) | O(nk) | O(nk) | O(n+k) | Yes |

---

## Selection Sort

Find the minimum in the unsorted portion, swap it to the front. O(n²) comparisons always.

```java
for (int i = 0; i < A.length; i++) {
    int minIndex = i;
    for (int j = i + 1; j < A.length; j++) {
        if (A[minIndex] > A[j]) minIndex = j;
    }
    swap(A, i, minIndex);
}
```

---

## Insertion Sort

Start at index 1. Walk backward swapping until the element is in place. Good for nearly-sorted data.

```java
for (int i = 1; i < Array.length; i++) {
    int j = i;
    while (j > 0 && Array[j] < Array[j - 1]) {
        swap(Array, j, j - 1);
        j--;
    }
}
```

> [!note] Single-element array is sorted by definition — that's why outer loop starts at index 1.

---

## Merge Sort

Divide-and-conquer. Split in half recursively until single elements, then merge sorted halves. Always O(n log n).

```java
void mergeSort(int[] numbers, int start, int end) {
    if (start < end) {
        int mid = (start + end) / 2;
        mergeSort(numbers, start, mid);
        mergeSort(numbers, mid + 1, end);
        merge(numbers, start, mid, end);
    }
}
```

Merge step: two pointers walk both halves, copying smaller element each time. O(n) space for the temp array.

---

## Quick Sort

Pick a pivot (middle element), partition into low/high, recurse on each part. O(n²) worst case when pivot is always min/max (already sorted input with bad pivot choice).

```java
void quicksort(int[] numbers, int low, int high) {
    if (high <= low) return;
    int lowEnd = partition(numbers, low, high);
    quicksort(numbers, low, lowEnd);
    quicksort(numbers, lowEnd + 1, high);
}
```

Partition: two pointers scan inward from both ends, swapping when `numbers[low] >= pivot` and `numbers[high] <= pivot`.

> [!important] Quick sort is usually fastest in practice (cache-friendly, in-place) despite O(n²) worst case. Use median-of-three pivot selection to avoid worst case on sorted input.

---

---

## Shell Sort

Treats the array as interleaved sub-arrays, sorts each with insertion sort, then closes the gaps. Ends with a final gap of 1 (regular insertion sort). Tends to perform O(N^(3/2)) with good gap sequences.

**Gap selection:** powers-of-2 minus 1 in descending order. For 100 elements: `[63, 31, 15, 7, 3, 1]`.

```java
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

void shellSort(int[] numbers, int[] gapValues) {
    for (int g = 0; g < gapValues.length; g++) {
        for (int i = 0; i < gapValues[g]; i++) {
            insertionSortInterleaved(numbers, i, gapValues[g]);
        }
    }
}
```

> [!note] `insertionSortInterleaved(arr, 0, 1)` is equivalent to regular insertion sort. Shell sort converges to this as the final pass.

---

## Radix Sort

Integer-only. Uses 10 buckets (one per digit 0–9). Sort from least-significant to most-significant digit. O(nk) where k = number of digits in the max value.

```java
void radixSort(int[] numbers) {
    // 10 buckets for digits 0-9
    ArrayList<ArrayList<Integer>> buckets = new ArrayList<>();
    for (int i = 0; i < 10; i++) buckets.add(new ArrayList<>());

    int maxDigits = radixGetMaxLength(numbers);
    int pow10 = 1;

    for (int digitIndex = 0; digitIndex < maxDigits; digitIndex++) {
        // Distribute into buckets by current digit
        for (int num : numbers) {
            int bucketIndex = (Math.abs(num) / pow10) % 10;
            buckets.get(bucketIndex).add(num);
        }
        // Copy back
        int copyIndex = 0;
        for (ArrayList<Integer> bucket : buckets) {
            for (int num : bucket) numbers[copyIndex++] = num;
            bucket.clear();
        }
        pow10 *= 10;
    }
    // Separate negatives (reversed) then non-negatives
}

int radixGetMaxLength(int[] numbers) {
    int maxDigits = 0;
    for (int num : numbers) {
        int digits = (num == 0) ? 1 : (int) Math.floor(Math.log10(Math.abs(num))) + 1;
        if (digits > maxDigits) maxDigits = digits;
    }
    return maxDigits;
}
```

> [!note] For negative integers: after the main loop, collect negatives into a list and non-negatives into another, then combine negatives (reversed) + non-negatives into the final array.

---

> [!gap] No Python implementations — all Java. Timsort (Python's built-in, merge + insertion hybrid) not covered.
