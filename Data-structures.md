- Implement put/get methods of a fixed size cache with LRU replacement algorithm.
- Given two binary trees, write a compare function to check if they are equal or not. Being equal means that they have the same value and same structure.
- Design a stack. We want to push, pop, and also, retrieve the minimum element in constant time.

### Trees
- Given a binary tree, programmatically you need to prove it is a binary search tree.
- :point_down: How to check if a binary tree is balanced or not?
- How do you put a Binary Search Tree in an array in a efficient manner. Hint :: If the node is stored at the ith position and its children are at 2i and 2i+1(I mean level order wise)Its not the most efficient way.
- Tree search algorithms. Write BFS and DFS code, explain run time and space requirements. Modify the code to handle trees with weighted edges and loops with BFS and DFS, make the code print out path to goal state.

### Dictionary
- What method would you use to look up a word in a dictionary?

### Linked lists
- [x] Given two linked lists, return the intersection of the two lists: i.e. return a list containing only the elements that occur in both of the input lists.

``` C
Once two linked list intersect, the rest of elements belong to both lists

A1 -> A2 \
           -> A3,B3 -> A4,B4 -> NULL
B1 -> B2 /

struct node {
     int val;
     struct node *next;
}

int list_lenght(const struct node *head)
{
     int l = 1;

     if (!head)
        return 0;

     for(; head->next; l++);
     
     return l; 
}

struct node *get_common_part(const struct node *head1, const struct *head2)
{
       struct node *f, *s;
       int l1 = list_lenght(head1);
       int l2 = list_lenght(head2);
       int delay;

       if (!l2 || !l2)
           return NULL;

      if (l1 >= l2) {
          f = head1; s = head2;
          delay = l1 - l2;
      } else {
          f = head2, s = head1;
          delay = l2 - l1;
      }
    for(; delay; delay--, f = f->next);

    while(f) {
        if (f == s)
            return f;
        f = f->next;
        s = s->next
    }
    return NULL;    
}
```

- [x] Write a function to find the middle node of a single link list.

``` C
// Find length and iterate list again for length/2 

struct node *get_middle(const struct *node head)
{
     int n = list_lenght(head), i;
     
     if (!n)
         return NULL;
    
     for (i = 0; i < n/2; ++i, head = head->next);

     return head; 
}

 // Slow and fast pointer

struct node *get_middle(const struct *node head)
{
     struct node *fast = head, *slow = head;
     if (!head)
        return NULL;

     if (head->next)
        return head;

     while (fast->next) {
           fast = fast->next;
           if (fast->next)
              fast = fast->next;
           else
               return slow;

           slow = slow->next; 
     }
     return slow;   
}
```


- [ ] There is a linked list of numbers of length N. N is very large and you don’t know N. You have to write a function that will return k random numbers from the list. Numbers should be completely random. Hint: 1. Use random function rand() (returns a number between 0 and 1) and irand() (return either 0 or 1) 2. It should be done in O(n).
- [ ] How to find the 3rd element from end, in a singly linked, in a single pass?