
<iframe src="https://www.youtube.com/embed/t_LJ1Gh1AAw" frameborder="0" allow="autoplay; encrypted-media" allowfullscreen></iframe>

### Intuition

   - Deletion in a 2-3 tree is again different from that of a Binary Search tree. Recall that, in a 2-3 tree there are two types of nodes viz., 2-Node and 3-Node. When we delete a data element from a node of a 2-3 tree, the properties of the tree might be violated.
  -  In order to maintain the properties of a 2-3 tree even after deletion of a data element, we perform operations such as merging and redistribution of elements in the tree.

### Delete a data element from an internal node.
<img src="images/delete1.jpg"/>

### Delete a data element from leaf node.
<img src="images/delete2.jpg"/>

### Algorithm

  1. If the data element to be deleted is the only element in the tree, delete the node and we're done.
  2. If the data element to be deleted is present in a leaf, delete the data element. If the leaf still has a data element, we're done. If the leaf becomes empty, the 2-3 tree property is violated. To correct this, we perform redistribution (if an adjacent sibling has two data elements, one of them moves up to the parent and a parent element moves down into the empty leaf) or merging (otherwise, the empty leaf is combined with a sibling and an element from the parent), so that the property is preserved. Merging can leave the parent empty, and the repair then continues one level up.
  3. If the data element to be deleted is present in an internal node, replace this data element with its inorder predecessor (the largest element in its left subtree) or its inorder successor (the smallest element in its right subtree). Either one is always in a leaf. Now, delete that element from its leaf according to step 2. The demo in this experiment uses the inorder predecessor.


