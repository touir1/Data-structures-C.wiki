## LinkedList functions and how to use ##

```c
/**
* instantiate a new LinkedList
*
* parameters:
* - valuesType(TYPES_CLASS): the type of the data contained in the LinkedList
*
* returns: LinkedList
**/
LinkedList NewLinkedList(TYPES_CLASS valuesType);

/**
* adds an element to a LinkedList
*
* parameters:
* - self(LinkedList): the LinkedList where we would add the element
* - element(void*): the element to add to the LinkedList
* - position(int): the position where to add the LinkedList
*
* returns: void
**/
void (*add)(LinkedList self, void* element, int position);

/**
* removes an element from a LinkedList using its index
*
* parameters:
* - self(LinkedList): the LinkedList from where we are going to remove the element
* - position(int): the index of the element in the LinkedList
*
* returns: void
**/
void (*removeByIndex)(LinkedList self, int position);

/**
* searches an element in a LinkedList
*
* parameters:
* - self(LinkedList): the LinkedList where we are going to look for the element
* - element(void*): the element we are looking for in the LinkedList
*
* returns: int: the position of the element in the LinkedList
**/
int (*search)(LinkedList self, void* element);

/**
* gets an element by index from a LinkedList
*
* parameters:
* - self(LinkedList): the LinkedList where we are going to look for the element
* - position(int): the position of the element we are looking for in the LinkedList
*
* returns: void*: the element we are looking for
**/
void* (*get)(LinkedList self,int position);

/**
* sets an element by index in a LinkedList
*
* parameters:
* - self(LinkedList): the LinkedList where we are going to add the element
* - element(void*): the element we are going to add
* - position(int): the position in which we are going to add the element
*
* returns: void
**/
void (*set)(LinkedList self, void* element, int position);

/**
* prints out the content of the LinkedList
*
* parameters:
* - self(LinkedList): the LinkedList which is going to be printed
*
* returns: void
**/
void (*printList)(LinkedList self);

/**
* function which destroys the LinkedList
*
* parameters:
* - self(LinkedList): the LinkedList where we would add the element
*
* returns: void
**/
void (*destruct)(LinkedList self);

// utility functions
```
### utility functions ###
```c
/**
* default compare function for the elements
*
* parameters:
* - element1(void*): the first element to compare
* - element2(void*): the second element to compare with
*
* returns: int -> 1 if element1 > element2, -1 if element1 < element2 0 otherwise
**/
int (*compare)(void* element1, void* element2);

/**
* prints out an element
*
* parameters:
* - element(void*): the element which is going to be printed
* - valueType(TYPES_CLASS): the type of the element which is going to be printed
*
* returns: void
**/
void (*printElement)(void* element, TYPES_CLASS valueType);
    
/**
* default destruct function for an element
*
* parameters:
* - element(void*): the element to destruct
* - valueType(TYPES_CLASS): the type of the element which is going to be destroyed
*
* returns: void
**/
void (*destructElement)(void* element, TYPES_CLASS valueType);
```

### example ###
```c
//create the list
LinkedList l = NewLinkedList(INT_TYPE);

//adding 1 to the list at position 0
l->add(l,1,0);

//printing list
l->printList(l);

//searching for 3 in list
l->search(l,3);

//getting element in index 1
l->get(l,1);

//setting the value 11 in the element in index 2
l->set(l,11,2);

//removing the element at index 1 from the list
l->removeByIndex(l,1);

//destruct the list
l->destruct(l);
```