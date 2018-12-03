| Emmanuel Roberson |
| :---              |
| s188038|
| Code Design and Data Structures|

## I. Requirements

1. Description of Problem

    - **Name**: Dynamic Array

    - **Problem Statement**: Dynamic Array classes
    - **Problem Specifications**: Insert, Search, Sort, and Remove Functions

2. Input Information
- N/A

3. Output Information
- N/A
   
4. User Interface Information
- N/A

## II. Design

1. _System Architecture_

| DynamicArray<Type>
|:-----------
| + DynamicArray()
| + InsertLast(type&): void
| + Delete(Type&): void
| + GetData(int): Type
| + SortLeastToGreat(): void
| - data: Type*
| - filled_indexes: int
| - total_length: int

2. _User Interface GIF_

- N/A

1. _Object Information_
     - Class
        -  **Name**: DynamicArray<Type>
            -  Description: Holds the array, as well as functions that allow for insertion and deletion
            - Base Class: N/A
            - **Attributes**:
                - Name: data
                    - Description: Array holding the data
                    - Type: Type*
                    - Range of Acceptable Values: Any Type value
                - Name: filled_indexes
                    - Description: Number of currently filled indexes
                    - Type: integer
                    - Range of Acceptable Values: Any integer
                - Name: total_length
                    - Description: Size of the array
                    - Type: integer
                    - Range of Acceptable Values: Any integer                                        
            - **Operations**:
                - Prototype: DynamicArray()
                    - Description: Constructor
                    - Pre-Condition: N/A
                    - Post-Condition: filled_indexes = 0, total_length = 2, data is pointing to an array of size 2
                    - Visibility: Public
                - Prototype: InsertLast(Type&)
                    - Description: Inserts data into the array
                    - Pre-Condition: A dynamic array is instantiated
                    - Post-Condition: The argument is inserted into the array, filled_indexes increases
                    - Visibility: Public
                - Prototype: Delete(Type&)
                    - Description: Deletes the data matching the argument from the array
                    - Pre-Condition: A dynamic array is instantiated
                    - Post-Condition: The values matching the argument are deleted from the array
                    - Visibility: Public
                - Prototype: GetData(int)
                    - Description: Returns the data from data with the index of the argument
                    - Pre-Condition: A dynamic array is instantiated
                    - Post-Condition: The data in the index is returned
                    - Visibility: Public
                - Prototype: SortLeastToGreat
                    - Description: Sorts data from least to greatest
                    - Pre-Condition: A dynamic array is instantiated
                    - Post-Condition: The data in data is sorted from least to greatest
                    - Visibility: Public

                                        

                                    
## III Implementation Documentation

**DynamicArray.h**
```c++
#include <iostream>

template <class Type>
class DynamicArray
{
public:
	
	DynamicArray();

	void InsertLast(Type&);

	void Delete(Type&);

	Type GetData(int);

	void SortLeastToGreat();

private:

	Type* data;

	int filled_indexes;

	int total_length;
};

template<class Type>
DynamicArray<Type>::DynamicArray()
{
	filled_indexes = 0;
	total_length = 2;
	data = new Type[total_length];
}

template<class Type>
void DynamicArray<Type>::InsertLast(Type & new_data)
{
	if (filled_indexes == total_length)
	{
		total_length *= 2;
		Type* temp = new Type[total_length * 2];
		int tempLength = 0;
		while (tempLength < total_length)
		{
			temp[tempLength] = data[tempLength];
			tempLength++;
		}

		delete data;
		data = temp;

		data[filled_indexes++] = new_data;
	}
	else
	{
		data[filled_indexes++] = new_data;
	}
}

template<class Type>
void DynamicArray<Type>::Delete(Type & deleted_data)
{
	Type* temp = new Type[total_length];
	int tempCurr = 0;

	for (int i = 0; i < filled_indexes; i++)
	{
		if (data[i] != deleted_data)
		{
			temp[tempCurr++] = data[i];
		}
	}
	filled_indexes--;
	delete data;
	data = temp;
}

template<class Type>
 Type DynamicArray<Type>::GetData(int index)
{
	 return data[index];
}

template <class Type>
void DynamicArray<Type>::SortLeastToGreat()
{
	for (int i = 0; i < filled_indexes; i++)
	{
		for (int j = i; j < filled_indexes; j++)
		{
			if (data[i] > data[j])
			{
				Type temp = data[i];
				data[i] = data[j];
				data[j] = temp;
			}
		}
	}
}
```

**main.cpp**
```c++
#include "DynamicArray.h"

int main()
{
	DynamicArray<int>* test = new DynamicArray<int>();

	int nums[10] = { 0,1,2,3,4,5,6,7,8,9 };

	test->InsertLast(nums[0]);
	test->InsertLast(nums[1]);
	//expected
	//total will be 4, filled indexes will be 3
	test->InsertLast(nums[2]);
	//result
	//total be 4, filled indexes be 3
	test->InsertLast(nums[3]);

	//expected
	//total will be 8, filled indexes will be 5
	test->InsertLast(nums[4]);
	//result
	//total be 8, filled indexes be 5

	//expected
	//total will be 8, filled indexes will be 4
	test->Delete(nums[0]);
	//result
	//total be 8, indexes be 4

	int temp = test->GetData(2);

	//expected
	//data in test wil be sorted from least to greatest
	test->SortLeastToGreat();
	//result
	//data in test is sorted from least to greatest
}
```
