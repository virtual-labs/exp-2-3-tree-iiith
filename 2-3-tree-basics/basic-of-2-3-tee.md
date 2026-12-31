

<iframe src="https://www.youtube.com/embed/acwLDUYG3ik" frameborder="0" allow="autoplay; encrypted-media" allowfullscreen></iframe>

### Definition

A 2-3 tree is a perfectly balanced search tree. It is not a binary tree: each internal node has either 2 or 3 children, which is where the name comes from. In a 2-3 tree, every path from the root to a leaf has the same length, so the data structure guarantees O(log n) time in the worst case for search, insertion and deletion. Each key is stored only once.

### 2-3 Nodes

There are three types of nodes in a 2-3 tree

   - **2 Node:** An internal node is a 2-node if it has one data element and two children.
   - **3 Node:** An internal node is a 3-node if it has two data elements and three children.
   - **Leaf Node:** A leaf node has no children. It holds one or two data elements.

### Pictorial Representation of 2-3 tree nodes 
<img src="images/2-3Nodes.jpg"/>

### Properties of 2-3 tree

2-3 tree has the following properties:

  -  Every internal node is a 2-node or a 3-node.
  -  All leaves are at the same level.
   - All data is kept in sorted order. This means that:
      - In a 2-node with data element k, data items in the left subtree are smaller than k and data items in the right subtree are greater than k.
      - In a 3-node with data elements a < b, data items in the left subtree are smaller than a, data items in the middle subtree lie between a and b, and data items in the right subtree are greater than b.

### 2-3 Tree vs BST

  -  The main advantage with 2-3 trees is that it is balanced in nature as opposed to a binary search tree whose height in the worst case can be O(N).
  -  Due to this, the worst case time-complexity of operations such as search, insertion and deletion is O(Log(N)) as the height of a 2-3 tree is O(Log(N)).

