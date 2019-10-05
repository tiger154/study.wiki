- Big-O: nlog2n
- Heap: To find a max or min value using b-tree. 
- B-tree: Balanced binary tree 
   - Child nodes are maximum of two only
   - Put data left first 
   - All nodes are fully loaded without hole 

![](https://i.imgur.com/HBPzkwJ.png)
   
- Heap with array 
  - Heap structure can conver to 1 dimension-array easily like below
  ![](https://i.imgur.com/3sUWVY2.png)

- Fomular to find child node
```
left_index = 2 * index + 1
right_index = 2 * index + 2
```   
- Fomular to find parent node
```
parent_index = index/2
```   
