**1. What did you predict for Warmup.java, and what did it actually print? Explain the lines that surprised you.
My prediction:
7 5.0 0
Two
three

Output:
7 5.0 -126
Two
Three

Surprising was -126, when I googled that is the representation of overflow.

**2. What is the difference between the static variable totalProducts and the instance variable name?
static variable has the scope restricted to inside the class Product, i.e we can access or modify from outside but instance variable name is not like we can modify and assign from the outside class.

**3. What does the copy constructor do, and why does changing p2.name not change p1.name?
Copy constructor will create an copy object of the same class pointing to other memory space hence changing p2.name wont change p1.name

**4. Why does Java force you to write (int) average when converting a double to an int, and what happens to the decimal part?
Converting from a larger, higher-precision type (`double`) to a smaller type (`int`) is a narrowing conversion that risks losing data, so Java requires an explicit `(int)` cast to confirm you intend to do it. During this conversion, Java simply truncates (drops) the decimal part completely rather than rounding to the nearest whole number.
