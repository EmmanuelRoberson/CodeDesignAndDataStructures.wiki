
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


//////////////////          start         ///////////////////

1. _System Architecture_
    - [PDF for System Architecture](https://docs.google.com/document/d/1Utc1zORUhSX1zouGaKUPsxOg0LqMRpPufqmQtbe534Y)

2. _User Interface GIF_

    -  ![User Interface](https://media.giphy.com/media/2t9pwmW2l3fCrnbyXm/giphy.gif)


3. _Object Information_
     - Class
        -  **Name**: Hero
            -  Description: Data for a Hero instance
            - Base Class: N/A 
            - **Attributes**:
                - Name: mHealth
                    - Description: Represents the health of the Hero
                    - Type: int
                    - Range of Acceptable Values: Any integer value
                - Name: mAtk
                    - Description: Represents the damage done by the Hero
                    - Type: int
                    - Range of Acceptable Values: Any integer value
                - Name: mNumBlast
                    - Description: Represents number of times mAtk can be increased by (22 to 33)
                    - Type: int
                    - Range of Acceptable Values: Any integer value
                - Name: mNumSlice
                    - Description: Represents number of times mAtk can be increased by (2 - 150)
                    - Type: int
                    - Range of Acceptable Values: Any integer value
                - Name: mName
                    - Description: Represents the name of the Hero
                    - Type: string
                    - Range of Acceptable Values: Any amount of characters(except space)
                - Name: status
                    - Description: Represents a 'dead' or 'alive' status of the hero
                    - Type: string
                    - Range of Acceptable Values: any amount of characters
                - Name: mIsAlive
                    - Description: Represents a true or false value based on whether mHealth is 0 or not
                    - Type: bool
                    - Range of Acceptable Values: true or false
            - **Operations**:
                - Prototype: Hero();
                    - Description: Default constructor
                    - Pre-Conditions: N/A
                    - Post-Conditions:
                        - mHealth is assigned 750
                        - mAtk is assigned 60
                        - mNumBlast is assigned 3;
                        - mNumSlice is assigned 2;
                        - mIsAlive is assigned true
                        - mStatus is assigned "Alive";
                    - Visibility: Public
                - ProtoType: Dead();
                    - Description: Resets all member variables in Hero instance
                    - Pre-Contidion: Hero instance is created
                    - Post-Condition:
                        - mHealth is assigned 0
                        - mAtk is assigned 0
                        - mNumBlast is assigned 0
                        - mNumSlice is assigned 0
                        - mIsAlive is assigned false
                        - mStatus is assigned "Dead"
                    - Visibility: Public
                - Prototype: Fight(Hero&);
                    - Description: Decreases the argument Hero's mHealth by mAtk
                    - Pre-Condition: Two Hero instances are created
                    - Post-Condition: argument Hero's mHealth is decreased by by mAtk
                    - Visibility: Public
                - Prototype: CanTakeDamage(int)
                    - Description: Checks to see if the Hero's mHealth is 0, then decreases mHealth by the argument
                    - Pre-Condition: Hero instance is created
                    - Post-Condition: mHealth is decreased by the int argument
                    - Visibility: Public
                - Prototype: SetName();
                    - Description: Allows user input to give mName is a value
                    - Pre-Condition: Hero instance is created
                    - Post-Condition: mName is assigned tha value that the user input
                    - Visibility: Public
                - Prototype: PrintName();
                    - Description: Prints mName to the console
                    - Pre-Conditon: mName has a value, and a Hero instance is created
                    - Post-Conditon: mName is printed to the console
                - Prototype: DisplayStats();
                    - Description: Prints mName, mHealth, and status to the console
                    - Pre-Condition: Hero instance is created, mHealth has a value, mName has a value, and mStatus has a value
                    - Post-Condition: mName, mHealth, and status are printed to the console
     - Class
        - **Name**: Stack
            - Description: Represents a team of multiple hero instances
            - Base Class: NA
            - **Attributes**:
                - Name: mHeroData
                    - Description: pointer to the beginning a new Hero array of size 4
                    - Type: Hero*
                    - Range of Acceptable Values: Any Hero instance
                - Name: mHDIter
                    - Description: points to the beginning of mHeroData
                    - Type: Hero*
                    - Range of Acceptable Values: Any Hero instance
                - Name: mAliveHeroes
                    - Description: Keeps count of the number of alive Heroes in mHeroData
                    - Type: int
                    - Range of Acceptable Values: Any integer value
                - Name: mTotalHeroes
                    - Description: Keeps track of the total number of Heroes in mHeroData
                    - Type: int
                    - Range of Acceptable Values: Any integer value
                - Name: mAreAlive
                    - Description: tells if every Hero in mHeroData is alive
                    - Type: bool
                    - Range of Acceptable Values: true or false
            - **Operations**:
                - Prototype: Stack();
                    - Description: Constructor for a stack instance
                    - Pre-Condition: N/A
                    - Post-Condition:
                        - mHDIter is pointing to the the beginning of mHeroData
                        - mAreAlive is assigned true
                    - Visibility: Public
                - Prototype: CanPushHero(Hero&)
                    - Description: adds Hero& instance to mHeroData
                    - Pre-Condition: A hero instance is created, stack instance is created
                    - Post-Condition: mHeroData has a new Hero in the array, mTotalHeroes is incremented, mAliveHeroes is incremented
                    - Visibility: Public
                - Prototype: AreDead();
                    - Description: Checks to see if each hero in mHeroData is dead
                    - Pre-Condition: mHeroData must consist of at least 1 Hero
                    - Post-Condition: returns true if all are dead, false if not
                    - Visibility: Public
                - Prototype: CanPop();
                    - Description: Decremented mAliveHeroes if a new Hero dies
                    - Pre-Condition: At least 1 hero in mHeroData has to be alive
                    - Post-Condition: mAliveHeroes will be decremented if a new Hero has died
                    - Visibility: Public
                - Prototype: Top();
                    - Description: returns the mHeroData index 0
                    - Pre-Condition: mHeroData must have at least 1 hero
                    - Post-Condition: mHeroData of index 0 is returned
                    - Visibility: Public
                - Prototype: SortByHealth();
                    - Description: Sorts each Hero in mHeroData by health from greatest to least
                    - Pre-Condition: mHeroData must consist of at least 1 Hero
                    - Post-Condition: The Heroes in mHeroData are sorted by health from greatest to least
                    - Visibility: Public
     - Class
        - **Name**: Arena
            - Description: Uses two stacks, and cmakes each Hero fight
            - Base Class: N/A
            - **Attributes**:
                - Name: mTeamPicker
                    - Description: Assigned a random number to pick a team
                    - Type: int
                    - Range Of Acceptable Values: Any integer Value
            - **Operations**:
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