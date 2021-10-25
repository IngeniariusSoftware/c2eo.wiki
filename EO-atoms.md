```java
[] > array
  [] > empty /bool          // Is it empty?
  [] > length /int          // Obtain the length of the array
  [i] > get /?              // Take one element from the array, at the given position
  [x] > append /array       // Create a new array with this element added to the end of it
  [a f] > reduce /a         // Reduce from start "a" using the function "f"
  [f] > each /bool          // For each array element dataize the object
  [f] > mapi /array         // Map with index.
  [f] > map                 // Map without index.
    ^.mapi > @
      [x i]
        ^.f x > @


[] > bool
  [b] > eq /bool            // Equal to another bool?
  [t f] > if /?             // If true, return "t", otherwise "f"
  [] > not /bool
  [x...] > and /bool
  [x...] > or /bool
  [f] > while /int          // While this is true copies the object with "i"


[] > bytes
  [b] > eq /bool            // Equals to another bytes
  [] > size /int            // Total number of bytes
  [start len] > part /bytes // Take a part of the line


[data] > char
  [c] > eq /bool            // Compares with another char
  [] > as-string            // Converts char to string
    sprintf "%c" ^ > @


[msg] > error


[] > float
  [x] > eq /bool            // Tests that $ = x
  [x] > neq /bool           // Tests that $ ≠ x
  [x] > less /bool          // Tests that $ < x
  [x] > leq /bool           // Tests that $ ≤ x
  [x] > greater /bool       // Tests that $ > x
  [x] > geq /bool           // Tests that $ ≥ x
  [x] > mul /float          // Multiplication of $ and x
  [x] > add /float          // Sum of $ and x
  [] > neg /float           // Negation of $
  [] > signum /float        // Sign of $ (-1.0, 0.0, or 1.0)
  [] > as-int /int          // Converts this to int
  [x] > sub                 // Difference between $ and x
    ^.add (x.neg) > @

  [x] > pow /float          // x'th power of $
  [x] > div                 // Quotient of the division of $ by x
    ^.mul (x.pow -1.0) > @

  [] > abs /float           // Absolute value of $ (i.e., with no sign)


[] > int
  [x] > eq /bool            // Tests that $ = x
  [x] > neq /bool           // Tests that $ ≠ x
  [x] > less /bool          // Tests that $ < x
  [x] > leq /bool           // Tests that $ ≤ x
  [x] > greater /bool       // Tests that $ > x
  [x] > geq /bool           // Tests that $ ≥ x
  [] > neg /int             // Change the sign of the number
  [x] > add /int            // Add to the current one
  [] > abs                  // Absolute value of $ (i.e., with no sign)
  [x] > sub                 // Subtract from the current one
    ^.add (x.neg) > @

  [x] > mul /int            // Multiply this one by another int
  [x] > div /int            // Divide this one by another int
  [x] > mod /int            // Calculate MOD
  [x] > pow /int            // Make it power x
  [] > as-float /float      // Converts this to float


[] > memory /?
  [x] > write /bool         // Write into it. The object will be dataized before writing.
  [] > is-empty /bool       // The memory hasn't been written yet?


[] > random /float


[] > regex                  // Regular expression in Perl format, for example: /[a-z]+/i
  [txt] > match /array      // Match the text and return the array of matched groups
  [txt] > matches           // Matches
    (^.match txt).empty.not > @


[steps...] > seq /bool


[] > string
  [x] > eq /bool            // Is true if both strings are equal
  [] > length /int          // Get the length of it
  [] > trim /string         // Trim it from both sides
  [] > as-int /int          // Make an integer out of this string
  [] > as-float /float      // Make a float out of this string
  [p] > char-at /char       // Take a char from the given position
  [] > as-bytes /bytes      // Turn it into bytes.


[text] > stdout /bool

[format args...] > sprintf /string
```