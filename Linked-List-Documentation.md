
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
                -  Name: last
                    - Description: Keeps track of the last node in the list
                    - Type: nodeType<Type<Type>>*
                    - Range Of Acceptable Values: any nodeType<Type<Type>> 
            - **Operations**:
                - Prototype: operator = (const linkedListBase<Type<Type>>&)
                    - Description: overloaded assignment operator
                    - Pre-Condition: N/A
                    - Post-Condtion: copies of the argument list's nodes are put into the list
                    - Visibility: Public
                - Prototype: initializeList()
                    - Description: assigns values to count, first, and last
                    - Pre-Condition: an instance of a list is made
                    - Post-Condition: values are assigned to count, first, last
                    - Visibility: Public
                -  Prototype: isEmptyList()
                    - Description: returns a boolean based on the number of nodes in the list
                    - Pre-Condition: an instance of a list is made 
                    - Post-Condition: a boolean is returned
                    - Visibility: Public
                 -  Prototype: print()
                    - Description: prints the values in each node to the console
                    - Pre-Condition: an instance of a list is made
                    - Post-Condition: the values in each node is printed to the console
                    - Visibility: Public
                 -  Prototype: length() 
                    - Description: returns the number of nodes in the list
                    - Pre-Condition: an instance of a list is made
                    - Post-Condition: number of nodes in the list is returned
                    - Visibility: Public
                 -  Prototype: destroyList()
                    - Description: deletes all of the nodes in the list
                    - Pre-Condition: an instance of a list is made
                    - Post-Condition: all nodes in the list are deleted
                    - Visibility: Public
                 -  Prototype: front()
                    - Description: returns the data in the first node
                    - Pre-Condition: an instance of a list is made
                    - Post-Condition: the data in the first node is returned 
                    - Visibility: Public
                 -  Prototype: back()
                    - Description: returns the data in the last node
                    - Pre-Condition: an instance of a list is made
                    - Post-Condition: the data in the last node is returned
                    - Visibility: Public
                 -  Prototype: search(const Type&)
                    - Description: returns a boolean based on whether any of the nodes contains data equal to the argument
                    - Pre-Condition: N/A
                    - Post-Condition: N/A
                    - Visibility: Public
                 -  Prototype: insertFirst(const Type&)
                    - Description: inserts a node containing the value of the argument at the beginning of the list
                    - Pre-Condition: N/A
                    - Post-Condition: N/A
                    - Visibility: Public
                 -  Prototype: insertLast(const Type&)
                    - Description:  inserts a node containing the value of the argument at the end of the list
                    - Pre-Condition: N/A
                    - Post-Condition: N/A
                    - Visibility: Public
                 -  Prototype: deleteNode(const Type&)
                    - Description: deletes the node containing data equal to the argument
                    - Pre-Condition: N/A
                    - Post-Condition: N/A
                    - Visibility: Public
                 -  Prototype: begin()
                    - Description: 
                    - Pre-Condition: an instance of a list is made
                    - Post-Condition:
                    - Visibility: Public
                 -  Prototype: end()
                    - Description: 
                    - Pre-Condition: an instance of a list is made
                    - Post-Condition:
                    - Visibility: Public
                 -  Prototype: linkedListBase(const linkedListBase<Type<Type>>&)
                    - Description: copies the nodes in the argument list to this list
                    - Pre-Condition: N/A
                    - Post-Condition: copies of the nodes in the argument list are inserted into this list
                    - Visibility: 
                 -  Prototype: linkedListBase();
                    - Description: constructor
                    - Pre-Condition: N/A
                    - Post-Condition: count, first, and last are given values
                    - Visibility: Public
                 -  Prototype: ~linkedListBase()
                    - Description: deconstructs the list
                    - Pre-Condition: a list's constructor has been called
                    - Post-Condition: N/A
                    - Visibility: Public
                 -  Prototype: copyList(const linkedListBase<Type<Type>>&)
                    - Description: makes copies of the nodes in the argument list
                    - Pre-Condition: 
                    - Post-Condition:
                    - Visibility: Private
    - Class
        - **Name**: linkedListExtended<Type<Type>>
            - Description: linked list with the insert, delete, and search functions
            - Base Class: linkedListBase<Type<Type>>
            - **Operations**:
                 -  Prototype: search(const Type&)
                    - Description: returns a boolean based on whether any of the nodes contains data equal to the argument
                    - Pre-Condition: an instance of a list is made
                    - Post-Condition: a boolean is returned 
                    - Visibility: Public
                 -  Prototype: insertFirst(const Type&)
                    - Description: inserts a node containing the value of the argument at the beginning of the list
                    - Pre-Condition: an instance of a list is made
                    - Post-Condition: a node is inserted in the beginning of the list
                    - Visibility: Public
                 -  Prototype: insertLast(const Type&)
                    - Description:  inserts a node containing the value of the argument at the end of the list
                    - Pre-Condition: an instance of a list is made
                    - Post-Condition: a node is inserted at the end of the list
                    - Visibility: Public
                 -  Prototype: deleteNode(const Type&)
                    - Description: deletes the node containing data equal to the argument
                    - Pre-Condition: an instance of a list is made
                    - Post-Condition: the node with data equal to the argument is deleted
                    - Visibility: Public
            
                    
## III Implementation Documentation

**Node.h**
```c++

#pragma once
#include <iostream>

template <typename Type>
struct nodeType
{
	Type info;
	nodeType<Type> * nextLink;
};
```

**LinkedListIterator**
```c++
#pragma once
#include "Node.h"

template <typename Type>
class listIterator
{
public:
	listIterator();
	listIterator(nodeType<Type>*);//
	Type operator * ();//
	listIterator<Type> operator ++ ();//
	bool operator == (const listIterator<Type>&) const;
	bool operator != (const listIterator<Type>&) const;
private:
	nodeType<Type>* current;
};

template<typename Type>
inline listIterator<Type>::listIterator()
{
	current = nullptr;
}

template<typename Type>
listIterator<Type>::listIterator(nodeType<Type>* ex)
{
	current = ex;
}

template<typename Type>
Type listIterator<Type>::operator*()
{
	return this->current->info;
}

template<typename Type>
listIterator<Type> listIterator<Type>::operator++()
{
	//pre-increment
	this->current = this->current->nextLink;
	return *this;
}

template<typename Type>
bool listIterator<Type>::operator==(const listIterator<Type>& it) const
{
	return (this->current->info == *it);
}

template<typename Type>
bool listIterator<Type>::operator!=(const listIterator<Type>& it) const
{
	return (current != it.current);
}
```
**LinkedListBase.h**
```c++
#pragma once
#include "LinkedListIterator.h"

template <typename Type>
class linkedListBase
{
public:
	const linkedListBase<Type>& operator = (const linkedListBase<Type>&);
	void initializeList();
	bool isEmptyList() const;
	void print() const;
	int length() const;
	void destroyList();
	Type front() const;
	Type back() const;
	virtual bool search(const Type&) const = 0;
	virtual void insertFirst(const Type&) = 0;
	virtual void insertLast(const Type&) = 0;
	virtual void deleteNode(const Type&) = 0;
	listIterator<Type> begin();
	listIterator<Type> end();
	linkedListBase();
	linkedListBase(const linkedListBase<Type>&);
	~linkedListBase();
protected:
	int count;
	nodeType<Type>* first;
	nodeType<Type>* last;
private:
	void copyList(const linkedListBase<Type>&);
};

template<typename Type>
const linkedListBase<Type>& linkedListBase<Type>::operator=(const linkedListBase<Type>& other)
{
	copyList(other);
	return *this;
}

template<typename Type>
void linkedListBase<Type>::initializeList()
{
	first = nullptr, last = nullptr, count = 0;	
}

template<typename Type>
bool linkedListBase<Type>::isEmptyList() const
{
	return (count == 0);
}

template<typename Type>
void linkedListBase<Type>::print() const
{
	//if list is empty
	if (isEmptyList() == true)
	{
		std::cout << "EMPTY LIST" << std::endl;
		return;
	}

	nodeType<Type>* iter = first;
	for (int i = 0; i < count; i++)
	{
		std::cout << iter->info << " ";
		iter = iter->nextLink;
	}
	std::cout << std::endl;
}

template<typename Type>
int linkedListBase<Type>::length() const
{
	return count;
}

template<typename Type>
void linkedListBase<Type>::destroyList()
{
	if (isEmptyList() == false)
	{
		//dont use count in condition, because deleteNode() affects count
		for (int i = 0, j = count; i < j; i++)
			deleteNode(first->info);
	}
	initializeList();
}

template<typename Type>
Type linkedListBase<Type>::front() const
{
	//returns info of node that first is pointing to
	return first->info;
}

template<typename Type>
Type linkedListBase<Type>::back() const
{
	//returns info of node that last is pointing to
	return last->info;
}

template<typename Type>
listIterator<Type> linkedListBase<Type>::begin()
{
	listIterator<Type> iter(first);
	return iter;
}

template<typename Type>
listIterator<Type> linkedListBase<Type>::end()
{
	listIterator<Type> iter(last);
	return iter;
}

template<typename Type>
linkedListBase<Type>::linkedListBase()
{
	initializeList();
}

template<typename Type>
linkedListBase<Type>::linkedListBase(const linkedListBase<Type>& other)
{
	initializeList();
	copyList(other);
}

template<typename Type>
linkedListBase<Type>::~linkedListBase()
{
	initializeList();
}

template<typename Type>
void linkedListBase<Type>::copyList(const linkedListBase<Type>& other)
{
	destroyList();
	listIterator<Type> temp = begin();
	for(int i = 0; i < count; i++)
	{
		//i used insert last so the order of the nodes would be the same
		insertLast(*temp);
		temp++;
	}
}
```

**LinkedListExtended**
```c++
#pragma once
#include "LinkedListBase.h"

template <class T>
class linkedListExtended : public linkedListBase<T>
{
public:
	bool search(const T&) const override;
	void insertFirst(const T&) override;
	void insertLast(const T&) override;
	void deleteNode(const T&) override;
};

template<class T>
bool linkedListExtended<T>::search(const T& t) const
{
	nodeType<T>* type = new nodeType<T>{ t };
	for (int i = 0; i < this->count; i++)
	{
		if (type->info == t)
			return true;
	}
	return false;
}

template <class T>
void linkedListExtended<T>::deleteNode(const T& t)
{
	//do this if the list isnt empty
	if (this->isEmptyList() == false)
	{
		nodeType<T>* deleter = this->first, *trail = this->first;
		//checks to see if the first or last node has the value of the argument
		if (t == this->first->info)
		{
			this->first = this->first->nextLink;
			delete deleter;
			this->count--;
		}
		else if (t == this->last->info)
		{
			for (int i = 0; i < this->count - 2; i++)
				deleter = deleter->nextLink;
			this->last = deleter;
			deleter = deleter->nextLink;
			delete deleter;
			this->count--;
		}
		else
		{
			//moves deleter ahead of trail
			deleter = deleter->nextLink;
			while (deleter->info != t)
			{
				deleter = deleter->nextLink;
				trail = trail->nextLink;
			}
			trail->nextLink = deleter->nextLink;
			delete deleter;
			this->count--;
		}
	}
}

template<class T>
void linkedListExtended<T>::insertFirst(const T& t)
{
	//if there are two nodes in the list, then it connects the first to the last
	if (this->count == 2)
	{
		this->first->nextLink = this->last;
	}
	nodeType<T>* node = new nodeType<T>;
	node->info = t;
	this->count++;

	if (this->first == nullptr)
	{
		this->first = node;
		if (this->last == nullptr)
		{
			this->last = node;
		}
	}
	else
	{
		node->nextLink = this->first;
		this->first = node;
	}
}

template <class T>
void linkedListExtended<T>::insertLast(const T& t)
{
	//if there are two nodes in the list, then it connects the first to the last
	if (this->count == 2)
	{
		this->first->nextLink = this->last;
	}
	nodeType<T>* node = new nodeType<T>{ t };
	this->count++;

	if (this->last == nullptr)
	{
		this->last = node;
		if (this->first == nullptr)
		{
			this->first = node;
		}
	}
	else
	{
		this->last->nextLink = node;
		this->last = node;
	}
	this->last->nextLink = nullptr;
}
```
 **main.cpp**
 ```c++
#include "LinkedListExtended.h"

int main()
{
	nodeType<int>* node1 = new nodeType<int>{ 5 };
	nodeType<int>* node2 = new nodeType<int>{ 10 };
	nodeType<int>* node3 = new nodeType<int>{ 15 };
	nodeType<int>* node4 = new nodeType<int>{ 20 };

	//LINK LIST BASE FUNCTIONS

	linkedListExtended<int>* testList = new linkedListExtended<int>();
	linkedListExtended<int> begin;

	//expected:: true is returned
	testList->isEmptyList();
	//test:: true is returned

	//expected:: '5 10 15 20' is printed to the console
	testList->insertLast(node1->info);
	testList->insertLast(node2->info);
	testList->insertLast(node3->info);
	testList->insertLast(node4->info);
	testList->print();
	//expected:: '5 10 15 20' is printed to the console

	//expected:: 4 is returned
	testList->length();
	//test:: 4 is returned

	//expected:: count is 0, first is NULL, last is NULL
	testList->destroyList();
	//expected:: count is 0, first is NULL, last is NULL

	//expected:: 5 is returned
	testList->insertLast(node1->info);
	testList->insertLast(node2->info);
	testList->insertLast(node3->info);
	testList->insertLast(node4->info);
	testList->front();
	//test:: 5 is returned

	//expected:: 20 is returned
	testList->back();
	//test:: 20 is returned

	//extected:: iterator whose current is pointing to the same thing as first
	testList->begin();
	//test:: iterator whose current is pointing to the same thing as first

	//expected:: iterator whose current is pointing to the same thing as last
	testList->end();
	//test:: rator whose current is pointing to the same thing as last

	//expected:: a new list containing copies of nodes, of the list in the argument, is created
	linkedListExtended<int>* testList2(testList);
	//test:: testList2's first and last's address is the same as testList's
	//cannot create copies, beacause arguments take in the reference to the info passed in

	//LINK LIST EXTENDED FUNCTIONS

	//expected:: true is returned
	testList->search(node1->info);
	//test:: true is returned

	//expected:: testList's first->info is 100, count is 5
	testList->insertFirst(100);
	//test:: testList's first->info is 100, count is 5

	//expected:: testList's last->info is 200, count is 6
	testList->insertLast(200);
	//test::  testList's last->info is 200, count is 6

	//expected:: testList's last->info is 20, count is 5
	testList->deleteNode(200);
	//test:: testList's last->info is 20, count is 5

	//LIST ITERATOR FUNCTIONS

	//expected:: current is pointing to the same thing as first
	listIterator<int> iter(testList->begin());
	//test::   current is pointing to the same thing as first

	//expected:: 100 is returned
	*iter;
	//test:: 100 is returned

	//expected:: current->info is 5
	++iter;
	//test:: current->info is 5

	//done
}
 ```