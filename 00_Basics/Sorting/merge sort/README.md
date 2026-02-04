# Merge Sort

[TUF notes + Video](https://takeuforward.org/data-structure/merge-sort-algorithm/)

[W3school Note](https://www.w3schools.com/dsa/dsa_algo_mergesort.php)

[merge Sort code](mergesort.js)

[Merge Sort Visual Algo](https://visualgo.net/en/sorting)

## Complexity

| Name                  | Best            | Average             | Worst               | Memory    | Stable    |
| --------------------- | :-------------: | :-----------------: | :-----------------: | :-------: | :-------: |
| **Merge sort**        | n&nbsp;log(n)   | n&nbsp;log(n)       | n&nbsp;log(n)       | n         | Yes       |

## Merge Sort Algorithm in JavaScript

This document provides an implementation of the Merge Sort algorithm in JavaScript. Merge Sort is a divide-and-conquer algorithm that divides the input array into two halves, recursively sorts them, and then merges the sorted halves.

## JavaScript Implementation

```javascript
function sorting(nums, low, med, high) {
    let left = low;
    let right = med + 1;
    let temp = [];
    
    while (left <= med && right <= high) {
        if (nums[left] <= nums[right]) {
            temp.push(nums[left]);
            left++;
        } else {
            temp.push(nums[right]);
            right++;
        }
    }
    
    while (left <= med) {
        temp.push(nums[left]);
        left++;
    }
    
    while (right <= high) {
        temp.push(nums[right]);
        right++;
    }
    
    for (let i = low; i <= high; i++) {
        nums[i] = temp[i - low];
    }
    
    return nums;
}

function mergeSort(nums, low = 0, high = nums.length - 1) {
    if (nums.length == 1) return nums;
    if (low >= high) {
        return;
    }
    let med = Math.floor((low + high) / 2);
    mergeSort(nums, low, med);
    mergeSort(nums, med + 1, high);
    return sorting(nums, low, med, high);
}

let arr = [2, 3, 9, 6, 4, 7];
let low = 0;
let high = arr.length - 1;

console.log(mergeSort(arr, low, high));
