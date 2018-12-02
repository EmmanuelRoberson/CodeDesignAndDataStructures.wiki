| Emmanuel Roberson |
| :---              |
| s188038|
| Code Design and Data Structures |

## I. Requirements

1. Description of Problem

    - **Name**: Hashing and HashTables

    - **Problem Statement**: 
    - **Problem Specifications**: 

2. Input Information
- N/A

3. Output Information
- N/A
   
4. User Interface Information
- N/A

## II. Design

1. _System Architecture_

| HashContainer<T>
|:-----------
| - collection: T*
| - containerSize: unsigned int
| - hashTable: unsigned int*
| - length: int
| + operator[] (const std::string): T&
| + HashContainer<T>()
| + add(T, std::string): void

2. _User Interface GIF_

- N/A

1. _Object Information_
     - Class
        -  **Name**: HashContainer<T>
            -  Description: Container for hashed data
            - Base Class: N/A
            - **Attributes**:
                - Name: collection
                    - Description: Holds data that the hash key accesses 
                    - Type: T*
                    - Range of Acceptable Values: Any T value
                - Name: containerSize
                    - Description: Size of the container
                    - Type: unsigned int
                    - Range of Acceptable Values: any unsigned integer 
                - Name:hashtable
                    - Description: Holds the hash keys 
                    - Type:  unsigned int* 
                    - Range of Acceptable Values: Any unsigned int 
                - Name: length
                    - Description: Length of hashTable
                    - Type: int
                    - Range of Acceptable Values: Any integer value 
            - **Operations**:
                - Prototype: operator[](const std::string)
                    - Description: Overloaded subscript operator
                    - Pre-Condition: N/A
                    - Post-Condition: A T reference is returned
                    - Visibility: Public
                - Prototype: HashContainer<T>()
                    - Description: Constructor
                    - Pre-Condition: N/A
                    - Post-Condition: length = 0, containerSize = 100
                    - Visibility: Public
                - Prototype: add(T, std::string)
                    - Description: Adds a value to the collection
                    - Pre-Condition: A HashTable is inistantiated
                    - Post-Condition: The T data from the argument is added to the collection
                    - Visibility: Public

                                    
## III Implementation Documentation

**HashFunction.h**
```c++
#pragma once
#include <cmath>
#include <iostream>

namespace HashFunction
{
	//implementation of a basic addition hash
	unsigned int badHash(const char* data, unsigned int length);

	//ADD FUNCTIONS HERE
	unsigned int erHash(std::string);
}
```
**HashFunction.cpp**
```c++
#include "HashFunction.h"

unsigned int HashFunction::badHash(const char * data, unsigned int length)
{
	unsigned int hash = 0;

	for (unsigned int i = 0; i < length; ++i)
		hash += data[i];
	return hash;
}

unsigned int HashFunction::erHash(std::string string)
{
	char* ptr = &string[0];
	unsigned int hash = int(string[0]);
	for (unsigned int i = 0; i < strlen(ptr); ++i)
		hash += int(string[i]);
	return hash << hash;
}
```

**HashContainer.h**
```c++
#pragma once
#include "HashFunction.h"
#include <string>
using namespace HashFunction;

template <class T>
class HashContainer
{
private:
	T* collection = new T[100];
	unsigned int containerSize;
	unsigned int* hashTable = new unsigned int[100];
	int length;

public:
	T& operator[] (const std::string);
	HashContainer<T>();
	void add(T, std::string);
};


template<class T>
HashContainer<T>::HashContainer()
{
	length = 0;
	containerSize = 100;
}

template<class T>
T& HashContainer<T>::operator[](const std::string keyword)
{
	unsigned int index = HashFunction::erHash(keyword) % 100;
	return collection[index];
}

template<class T>
//data is data to be inserted, string is the keyword
void HashContainer<T>::add(T data, std::string keyword)
{
	unsigned int key = HashFunction::erHash(keyword);
	hashTable[key % 100] = key;
	collection[key % 100] = data;
}
```

**main.cpp**
```c++
#pragma once
#include "HashContainer.h"

int main()
{
	HashContainer<std::string> ages;
	ages.add("Emmanuel", "ER");
	ages.add("Robert", "RR");
	std::string myName = ages["ER"];
}
```
