
<iframe src="https://www.youtube.com/embed/gcTu6d_HGSo" frameborder="0" allow="autoplay; encrypted-media" allowfullscreen></iframe>


### Intuition

Insertion in a 2-3 tree is very different from insertion in a Binary Search Tree, because in a 2-3 tree a node can have one data item (2-Node) or two data items (3-Node). New data elements are never placed in a new node below a leaf. Instead, we first search for the new data element; the search ends at the leaf where it belongs. Then one of two conditions arises:

   - The leaf has only one data element. In this case, we simply add the new data element to the leaf, in sorted order.
   - The leaf already has two data elements, so it is full: it cannot accommodate any new element. Adding the new element overflows the node, which results in splitting of the node.

Each key is stored only once. If the key being inserted is already in the tree, the tree is not changed. In a symbol table built on a 2-3 tree (as in Sedgewick and Wayne, *Algorithms*, 4th edition), only the value stored with that key is updated, so no structural change happens.

### Insert in a node with only one data element
<img src="images/insert1.jpg"/>

### Insert in a node with two data elements whose parent contains only one data element.
<img src="images/insert2.jpg"/>

### Insert in a node with two data elements whose parent also contains two data elements.
<img src="images/insert3.jpg"/>

### Algorithm

  -  If the tree is empty, create a new node and insert the data item. **Done**.
  -  Otherwise, search for the new element. If it is already in the tree, the tree is not changed (a symbol table would only update the value stored with that key). **Done**.
  -  Otherwise, the search ends at a leaf. If this leaf has only one data element, insert the new element into it in sorted order. **Done**.
  -  If the leaf already has two data elements:
       - Insert the new element in its correct position; this creates a **temporary node** with three data items.
       - Split the temporary node into two nodes, one with the smallest and one with the largest data item, and move the middle (median) data item up into the parent.
       - If the parent had only one data element, it now has two. **Done**.
       - If the parent already had two data elements, the **parent becomes a temporary node with three elements**. Split it in the same way, moving its median element one level up, and repeat as needed.
       - If the root itself splits, its median element becomes a new root with one data element, and the height of the tree grows by one. **Done**.


