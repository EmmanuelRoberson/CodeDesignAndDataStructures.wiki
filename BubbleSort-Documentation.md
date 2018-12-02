| Emmanuel Roberson|
| :---              |
| s188038|
| Code Design and Data Structures|

## I. Requirements

1. Description of Problem

    - **Name**: Bubble Sort

    - **Problem Statement**: //To Do 
    - **Problem Specifications**: //To Do

2. Input Information
- N/A

3. Output Information
- N/A
   
4. User Interface Information
- N/A

## II. Design

1. _System Architecture_
 - N/A

2. _User Interface GIF_

- N/A

1. _Object Information_
- N/A
## III Implementation Documentation

**main.cpp**
```c++
#include <iostream>

//bubble sort from least to greatest
template <class Type>
void BubbleSort(Type arr[], int length)
{
	for (int i = 0; i < length; i++)
	{
		for (int j = i; j < length; j++)
		{
			if (arr[i] > arr[j])
			{
				Type temp = arr[i];
				arr[i] = arr[j];
				arr[j] = temp;
			}
		}
	}
}

int main()
{
	int testArray[10] = { 4, 52, 3, 5, 6, 63, 62, 19, 23, 55 };

	BubbleSort<int>(testArray, 10);

}
```