Welcome to the List-implementation-with-dynamically-linked-pointers wiki!

The application maintains a sorted List of unique integers.  
It uses dynamically linked list implementation for the list data structure.  
It randomly inserts integers to the list and as these integers are added, the list automatically inserts them into the correct position (sorted).  
The random order of the inserts ensures that some integers are added at the beginning, some at the end and some in the middle of the populated list.  
It inserts integers that are already in the list to verify that error condition.  
It then displays the list demonstrating that the list is sorted and does not contain any duplicates.  
It tries removing integers that are not in the list to verify that error condition and re-displays the list to verify it was unchanged.  
It then removes the items from the list in the reverse order they were inserted to verify that removing from the beginning, from the end, in the middle and removing the last works.  
It then attempts to display the empty list showing it is empty