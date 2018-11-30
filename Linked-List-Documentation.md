
| Emmanuel Roberson |
| :---              |
| s188038           |
| Code Design and Data Structures   |

## I. Requirements

1. Description of Problem

    - **Name**: Linked List

    - **Problem Statement**: You are tasked with creating a Linked List class, complete with Iterators. 
    
    - **Problem Specifications**: The class must implement a Single Linked List and support the following methods
        - pushfront(value) - add a new value to the front of the list
        - pushBack(value) - add a new value to the end of the list
        - insert(iterator, value) - add a new value one-past the specified iterator location
        - begin() - return an iterator to the first element
        - end() - return an iterator to a null element
        - first() - return the first elements by value, assert if no elements
        - last() - return the last elements by value, asset if no elements
        - count() - return how many elements exists in the list
        - erase(iterator) - remove an element by its iterator
        - remove(value) - remove all elements with matching value
        - popBack() - remove the last element
        - popFront() - remove the first element
        - empty() - return a Boolean, true if the list is empty, false otherwise
        - clear() - remove all elements from the list

2. Input Information
    - N/A

3. Output Information
    1. The values in each node in the list will be printed to the console.
   
4. User Interface Information
    - N/A

## II. Design

1. _System Architecture_

| nodeType<Type<Type>> 
|:-----------
| + info: Type
| + nextLink: nodeType<Type<Type>>

|listITerator<Type<Type>>
|:------------
|+ listIterator()
|+ listIterator(nodeType<Type<Type>>*)
|+ operator * (): Type
|+ operator ++ (): listIterator<Type<Type>>
|+ operator == (const listIterator<Type<Type>>&) const: bool
|+ operator != (const listIterator<Type<Type>>&) const: bool
|- current: nodeType<Type<Type>>

| linkedListBase<Type<Type>> 
|:-----------
| + operator = (const linkedListBase<Type<Type>>&): const linkedListBase<Type<Type>>&
| + initializeList(): void
| + isEmptyList() const: bool
| + print() const: void
| + length() const: int 
| + destroyList(): void
| + front() const: Type
| + back() const: Type
| + search(const Type&) = 0: bool
| + insertFirst(const Type&) = 0: void
| + insertLast(const Type&) = 0: void
| + deleteNode(const Type&) = 0: void
| + begin(): linkedListIterator<Type<Type>>
| + end(): linkedListIterator<Type<Type>>
| + linkedListType()
| + linkedListType(const linkedListType<Type<Type>>&: void
| + ~linkedListType()
| - copyList(const linkedListType<Type<Type>>&): void
| # count: int
| # first: nodeType<Type<Type>>*
| # last: nodeType<Type<Type>>*

|linkedListExtended<T<Type>>
|:------------
| + search(const T&) const override: bool
| + insertFirst(const T&) override: void
| + insertLast(const T&) override: void
| + deleteNode(const T&) override: void

2. _User Interface GIF_

- N/A

1. _Object Information_
     - Class
        -  **Name**: nodeType<Type<Type>>
            -  Description: Nodes that compose the linked list
            - Base Class: N/A 
            - **Attributes**:
                - Name: info
                    - Description: Holds the data in the node
                    - Type: Type
                    - Range of Acceptable Values: Any Type value
                - Name: nextLink
                    - Description: Pointer to a nodeType<Type<Type>
                    - Type: nodeType<Type<Type>>*
                    - Range of Acceptable Values: Any nodeType<Type<Type>> 
            - **Operations**:
                - N/A
     - Class
        - **Name**: listIterator<Type<Type>>
            - Description: An iterator for a linked list
            - Base Class: NA
            - **Attributes**:
                - Name: current
                    - Description: Points to the current node in a linked list
                    - Type: nodeType<Type<Type>>*
                    - Range of Acceptable Values: any node
            - **Operations**:
                - Prototype: listIterator()
                    - Description: Constructor for the listIterator
                    - Pre-Condition: N/A
                    - Post-Condition: curret is set to nullptr
                    - Visibility: Public
                - Prototype: listIterator(nodeType<Type<Type>>)
                    - Description: Constructor with argument list
                    - Pre-Condition: N/A
                    - Post-Condition: Current is set to the argument
                    - Visibility: Public
                - Prototype: operator * ()
                    - Description: Overloaded dereference operator
                    - Pre-Condition: N/A
                    - Post-Condition: The current node's data is returned
                    - Visibility: Public
                -  Prototype: operator ++ ()
                    - Description: Overloaded increment operator
                    - Pre-Condition: N/A
                    - Post-Condition: Current is moved to the next node in the list
                    - Visibility: Public
                -  Prototype: operator == (const listIterator<Type<Type>>&)
                    - Description: Overloaded equality operator
                    - Pre-Condition: N/A
                    - Post-Condition: A boolean is returned based on if both list's currents are the same
                    - Visibility: Public
                 -  Prototype: operator != (const listIterator<Type<Type>>&)
                    - Description: Overloaded inequlity operator
                    - Pre-Condition: N/A
                    - Post-Condition: A boolean is returned based on if both list's currents are the same
                    - Visibility: Public
     - Class
        - **Name**: linkedListBase<Type<Type>>
            - Description: The base class for a linked list
            - Base Class: N/A
            - **Attributes**:
                - Name: count
                    - Description: Keeps track of the number of nodes in the list
                    - Type: int
                    - Range Of Acceptable Values: Any integer Value
                -  Name: first
                    - Description: Keeps track of the first node in the list
                    - Type: nodeType<Type<Type>>*
                    - Range Of Acceptable Values: any nodeType<Type<Type>> 
                -  Name: count
                    - Description: Keeps track of the number of nodes in the list
                    - Type: int
                    - Range Of Acceptable Values: Any integer Value
            - **Operations**:
////////////////////////////////////
                - Prototype Arena();
                    - Description: Constructor for Arena;
                    - Pre-Condition: N/A
                    - Post-Condtion: mTeamPicker is assigned a value of either 0 or 1
                    - Visibility: Public
                - Prototype Battle(Stack*, Stack*)
                    - Description: Calls the top function of each stack, and calls the fight function on them
                    - Pre-Condition: Each Stack must have at least 1 Hero in mHeroData
                    - Post-Condition: The Hero returned in the top function of each stack has its health decremented
                    - Visibility: Public

## III Implementation Documentation