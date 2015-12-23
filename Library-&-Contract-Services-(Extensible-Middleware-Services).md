***

In addition to derived contract methods, DAVs can call outside solidity library functions. For example: 

```
library SortingAlgorithms {
    function selectionSort(uint[] arr) returns (uint[]) {
      uint minIdx; 
      uint temp;
      uint len = arr.length;
      for(var i = 0; i < len; i++){
        minIdx = i;
        for(var j = i+1; j<len; j++){
           if(arr[j]<arr[minIdx]){
              minIdx = j;
           }
        }
        temp = arr[i];
        arr[i] = arr[minIdx];
        arr[minIdx] = temp;
      }
      return arr;
    }
    
    ...
}

contract DAV {
    function DAV(){...}
    
    function sort(uint[] arr) internal returns (uint[]){
        return SortingAlgorithms.selectionSort(arr);
    }
}
```

The SortingAlgorithms library in this case provides access to sorting algorithms, such as selection sort, which might be helpful when ordering an unordered array of unsigned integers. While a function like this might be better provided internally as part of a derived contract's methods; here we could create a library of sorting algorithms that publicly provides the service.