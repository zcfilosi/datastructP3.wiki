***
## Make Tree
1. Get the middle of the sorted list and make it the root. 
2. Repeat step one for the left halves and right halves.
   * get the middle of the left half and make it the left child of root
   * get the middle of the right half and make it the right child of root
3. Stop when finished (size of the array is 1)


```
 Input:   List 1->2->3`
    Output: A Balanced BST 
         2   
       /  \  
      1    3 


Input:  List 1->2->3->4->5->6->7
Output: A Balanced BST
        4
      /   \
     2     6
   /  \   / \
  1   3  4   7  

Input:  List 1->2->3->4
Output: A Balanced BST
      3   
    /  \  
   2    4 
 / 
1

Input:   List 1->2->3->4->5->6
Output: A Balanced BST
      4   
    /   \  
   2     6 
 /  \   / 
1   3  5     
```