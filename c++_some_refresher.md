//The auto keyword

//object type declared after intialization

auto myText = string("Hello");

auto num = 5;

cout << myText;



/\*once an object type has been declared/choosen through 'auto' it cannont be changed

ie: auto num=5
Cannot be changed to num=9.99, it will cause compiler error
 
\*/


//Operators: !
      bool check=0;

      bool test=1;

      cout << !check << endl << !test << "\\n";

/\*Prints: 1 and 0. The symbol '!' changes the orignal value given of the bool value\*/


//String concat

string greeting = "Hello";

greeting.append(" World");

cout << greeting;

/\*prints: Hello World

another way is \*/

cout << greeting + " World";



//String length

string txt = "Hello";

cout << txt.length(); // gives 5  .size() also works


//String Access

string myString = "Hello";

cout << myString.at(1); //accesses 'e' or myString\[1]



//Full Sentences:

getline(cin, string\_name);



//No namespace std;

std::cout

std::cin

std::string


***//	Accesses C++ Math***

\#include <cmath>

int main(){

&#x09;cout << log(2);}

&#x09;cout << round(2.8); rounds up to nearest integer

&#x09;//max(x,y) calculates highest number in range

&#x09;

&#x09;

&#x09;

//Booleans

&#x09;FALSE=0

&#x09;TRUE=1

&#x09;can be an object or an expression

&#x09;

***//Short Hand If Else***

int num = 7;

string result = (num % 2 == 0)?"Even":"Odd";	//if 0 then "Even", else "Odd"

cout << result;



\*What is the ternary operator?: A short way of writing if-else statements

\*How many operands does the ternary operator consist of?: Three, (),?,:





//Switch

int day = 2;

switch (day) {

case 1:

      cout << "Saturday";

      break;

&#x20;

case 2:

      cout << "Sunday";

      break;

default:

&#x09;cout << "Weekend";

}



//Difference between Do-While and While loops: Do-While runs the condition at least once even if the condition is false.

//What happens if the variable in the do/while condition is not increased?: Loop will run forever



***//The Foreach Loop:***

int values\[3] = {10, 20, 30};

for (int i : values) {

    cout << i << " ";

}

\*Prints: 10 20 30

**\*for-each int i in values array print i\*\**



//Break and Continue: use break to fully exit loop, use continue to skip an iteration



//Omit Array Size:

Not declaring the size when initializing with values makes the compiler size based on the amount of values

If you try to add values outside of the given array length you will get an error



***//Get Array Size:***

int nums\[5] = {10,20,30,40,50};

int getArrayLength = sizeof(nums)/sizeof(nums\[0]);

cout << getArrayLength;

\*\*sizeof() returns the total number of bytes the array occupies, sizeof(array\[0]) returns the byte size of the element, each int is 4bytes so we get 20/4=5



//enum: A type that represents a group of constants

enum Level { LOW, MEDIUM, HIGH };

Level myVar = MEDIUM;



//References

string city = "Paris";

string \&destination = city; //memory address of destination is the same as city

destination = "London"

cout << city;//prints London



//Memory Address

int x = 5;

cout << \&x; // print memory address



//Pointers

int num = 42;

int\* ptr = \&num;

cout << \*ptr; // This also counts as dereferencing

\*\*What does a pointer store in C++?: The memory address of another variable



***//Function Pass By Reference: Allows the original value to be changed***

void changeValue(int \&num) {

num = 100;

}



int main() {

    int value = 50;

    changeValue(value);

    cout << value;
    return 0;
}



//Pass Arrays

void myFunction(int numVar\[5])

myfunction(array);





//Pass Structures: Passing a structure to a function makes a copy to not disturb the original

struct Car {

    string brand;

    int year;

};



void myFunction(Car c) {

cout << "Brand: " << c.brand << ", Year: " << c.year << "\\n";
}



int main() {

    Car myCar = {"Toyota", 2020};

    myFunction(myCar);

    return 0;
}

\*\*Output is: Toyota, 2020



//Function Overloading: Function with the same name, but different parameters

void greet() {

    cout << "Hello!";
}



void greet(string name) {

 cout << "Hello, " << name;
}



int main() {
    greet("Jenny");

    return 0;
}

\*\*Prints Jenny



//Recursion: Provides a way to breakdown complex problems into simple ones

void countdown(int n) {
    if (n > 0) {

    cout << n << " ";

    countdown(n-1);
    }
}



***//Lambda: use when you only need the function once and it's short***

int main() {

    auto message = \[] () {

      cout << "Hello World!\\n";

    };



    message();

    return 0;

}

\*\*Lambda Function with no parameters

int main() {

    auto add = \[](int a, int b) {

      return a + b;

    };



    cout << add(3, 4);

    return 0;

}

\*\*Lambda Function adding two numbers

void myFunction(function<void()> func) {

    func();

    func();

}



int main() {

    auto message = \[]() {

      cout << "Hello World!\\n";

    };



    myFunction(message);

    return 0;

}

\*\*what

\*\*\*\*

auto message = \[]() {

      cout << "Hello World!\\n";

};

This creates a lambda — essentially an anonymous function stored in the variable message. The \[] is the capture list (empty here, meaning it doesn't use any outside variables), and () is its parameter list (none).

void myFunction(function<void()> func) {

    func();

    func();

}

\-function<void()> is a standard library wrapper type that can hold any callable (lambda, function pointer, functor) that takes no arguments and returns void

\-func() just calls whatever callable was passed in

\-It calls it twice, so you get the output printed two times

\*\*\*\*

To capture a variable x by reference, write: \[\&x]().



int main() {

    for (int i = 1; i <= 3; i++) {

      auto show = \[i]() {

        cout << "Number: " << i << "\\n";

      };

      show();

    }

    return 0;

}

\*\*you can pass a variable on the outside i.e., \[i]()

auto add = \[](int a, int b) {

    return a + b;

};



cout << add(3, 4);

\*\*output is 7



//OOP(Object Oriented Programming): "Don't Repeat Yourself"

//Classes and Objects

\*A class is like a blueprint to make objects

class MyClass {

    public:

      int myNum;

};



int main() {

MyClass myObj;

myObj.myNum=15;

    cout << myObj.myNum;

    return 0;

}





//Class Methods

class MyClass {

    public:

      void myMethod() {

        cout << "Hello World!";

      }

};



int main() {

    MyClass myObj;

    myObj.myMethod();

    return 0;

}

\*\*Functions can also be declared like:

class Car {

    public:

      int speed(int maxSpeed);

};



int Car::speed(int maxSpeed) {

    return maxSpeed;

}



int main() {

    Car myObj;

    cout << myObj.speed(250)// insert code here

    return 0;

}





//Constructors

class MyClass {

    public:

      

MyClass(){

        cout << "Hello World!";

      }

};



int main() {

    

MyClass myObj;

    return 0;

}



//Constructor Overloading

What must be different for overloaded constructors in the same class?: The Number of types of parameters



//Access Specifiers

private: Restricted to inside the class, can't be inherited

public: Open to outside the class

protected: Restricted to the class and can be inherited. 



//Encapsulation

getter() and setter() functions to use private variables and increase security



//Inheritance

class MyOtherClass {

    public:

      void myOtherFunction() { cout << "Other content."; }

};



class MyChildClass : public MyOtherClass {};



int main() {

    MyChildClass myObj;

    myObj.myOtherFunction();

    return 0;

}


//Polymorphism: To perform a single action different ways
//Templates:
template <typename T>
T add(T a, T b) {
  return a + b;
}
**T represents a placeholder for a data type

create a Box object that stores an integer.
Box<int>intBox(50);

//Files
<fstream>
    -ofstream
    -ifstream

#include <iostream>
#include <fstream>
using namespace std;

int main() {
  ofstream MyFile("filename.txt");
  MyFile << "Writing to a file.";
  MyFile.close();
  return 0;
}

#include <fstream>
using namespace std;

int main() {
  string myText;
  ifstream MyReadFile("filename.txt");
  while (getline(MyReadFile, myText)) {
    cout << myText;
  }
  MyReadFile.close();
  return 0;
}

//Date
<ctime> allows us to work with dates and times
time() Retrives current date and time 
strftime() used to format a date into a specific string format

//Exceptions
keywords for exception handling in c++: try,throw,catch

try {
  int age = 15;
  if (age >= 18) {
    cout << "Access granted - you are old enough.";
  } else {
    throw (age);
  }
}
catch (int myNum) {
  cout << "Access denied - You must be at least 18 years old.";
  cout << "Age is: " << myNum;
}
**outputs "Access denied - You must be at least 18 years old. Age is: 15

catch(...)
**handles any type of exception


//Data Structures and STL
Stack: (LIFO) Last In First Out, allows elements to be added and removed only from the top
Map: Stores elements in key/value pairs?
Vector: similar to an array but can change in size dynamically
Queue: (FIFO) First In First Out

//List
*Major difference between a List and a Vector is that elements can be added or removed from both ends of a list, but a vector is optimized for adding/removing at the end. 
*You cannot access elements by index like a vector

//Stacks
push() adds an element to the top
pop() removes top element

//Queues
push() pushes element to the end of queue

queue<string> cars;
cars.push("Volvo");
cars.push("BMW");
cars.push("Ford");
cout << cars.front();
**outputs Volvo

//Deque
Allows for elements to be added or removed from both ends, while a queue only allows from one end
<deque>
You can access elements in a deque by index, like with vectors

deque<string> cars;
cars.push_back("Volvo");
cars.push_back("BMW");
cars.push_back("Ford");
cars.pop_front();
cout << cars.front();
**Prints BMW

//Sets
set<string> cars = {"Volvo", "BMW", "Ford", "Mazda"};
for (string car : cars) {
  cout << car << " ";
}
**Outputs "BMW, Ford, Mazda, Volvo
**Output is in alphabetical order
.insert() adds in a new element
.erase() removes an element

//Maps
Stores elements in key/value pairs with unique keys
A map cannot store multiple elements with the same key, if you try only the first one will be stored
.insert()
.erase()

//Iterators
vector<string> cars = {"Volvo", "BMW", "Ford"};
for (auto it = cars.begin(); it != cars.end(); ++it) {
  cout << *it << " ";
}

//Algorithms
sort() :Sorts elements in ascending order by default

vector<int> numbers = {1, 7, 3, 5, 9, 2};
sort(numbers.begin(), numbers.end());
for (int num : numbers) { cout << num << " "; }
**Prints out the vector from 1-9

find() :used to search for a specific element in a data structure

vector<int> numbers = {1, 7, 3, 5, 9, 2};
auto it = max_element(numbers.begin(), numbers.end());
cout << *it;
**returns 9






