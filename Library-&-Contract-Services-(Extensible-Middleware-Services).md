**Derived and Inherited Contracts**

Derived and inherited contracts can be thought of as middleware services that extend a high-level contract's utility through direct calls to functions of lower-level contracts.

lower-level contracts typically provide much of the internal functionality that a contract can use for non-public operations.

***
**Library Services**

In Ethereum, library contracts can be thought of traditional code libraries, except that these contracts are used inside of other contracts as services, or functions, for doing a specific task. For example, the library example below demonstrates a "Sorting Algorithms" library and provides an example of a selection sort algorithm in solidity code.

This function can be called from within another contract and return a result inside the contract where the call originated; it is a call that is made over the Ethereum network to another contract at a unique address.

Example:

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
        // returns a sorted array processed by the library above.
    }
}
```

The SortingAlgorithms library in this case provides access to sorting algorithms, such as selection sort, which might be helpful when ordering an unordered array of unsigned integers. While a function like this might be better provided internally as part of a derived contract's methods; here we could create a library of sorting algorithms that publicly provides the service.