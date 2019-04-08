Handy information about the c++ programming language! 
### Accelerated C++ by Andrew Koenig/Barbara E. Moo
This book is a compact introduction to C++. Below some notes I took

**1 - Strings**
- String literal: "Text example"; Character literal: 'c'
- `std::string s="Test"` //Copies the characters of the string literal into s
- `std::string stars(20, '*')` // n copies of a char literal. in this case 20 times *
- you can use + to concatenate two strings or a string and a string/char literal. But not two literals!
However, since + is left associative `s1="this" + s2 + "is possible"`
- `s.size()` returns the number of characters in s
- `wchar_t` type to hold wide characters. for example japanese symbols.
`std::string::size_type` unsigned integral type that can hold the size of any string. use this or `size_t` to store the return value of `string.size()` function. 

**2 - Looping and Counting**
- `x ? y : z` //y if x is true, otherwise z  
`x++` //increments x, returning the original value  
`++x` //inceremnts x, returning the new value
- `size_t` unsigned integral type that's used to hold the size of any objects. most functions who return or accept the size of an object use this type. [`short`>=16bits, `long`>=32bits]

**3 - Working with batches of data**
- `std::streamsize` type to represent io sizes. defined in the <ios> header. eg.:

   ```
   std::streamsize precs=std::cout.precision();  
   std::cout << std::setprecision(3) << somefloat << std::setprecision(precs) << std::endl;  
   works as well: std::streamsize precs=std::cout.precision(3);//sets precision to 3 and return the old value
   ```
- `vector<T>::size_type vsize=v.size();` size type for vector. typedef type vec_sz recommended
`sort(v.begin(), v.end());` to sort in non decreasing order  
`while(std::cin >> x);` read until error state  

**4 - Organizing programs and data**


