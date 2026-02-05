STUDY OF SET IN PHYTON

---

 **Aim**

To study the properties, operations, and applications of **sets and frozensets in Python**.

---

**Theory**

- **Definition**: A set in Python is an unordered, mutable collection of unique elements.  
- **Key Properties**:  
  - **Unordered** → Elements have no fixed position, so indexing is not supported.  
  - **Unique Elements** → Duplicates are automatically removed.  
  - **Mutable** → Elements can be added or removed (except in frozensets).  
- **Common Operations**:  
  - **Creation**: `{}` or `set()`  
  - **Adding/Removing**: `.add()`, `.remove()`, `.discard()`  
  - **Set Algebra**:  
    - Union (`|` or `.union()`) → Combines elements from both sets  
    - Intersection (`&` or `.intersection()`) → Common elements  
    - Difference (`-` or `.difference()`) → Elements in one set but not the other  
    - Symmetric Difference (`^`) → Elements present in either set but not both  
- **Frozenset**: An immutable version of a set. Once created, elements cannot be added or removed.  
- **Applications**:  
  - Removing duplicates from lists (e.g., student names).  
  - Finding common or distinct items (e.g., subjects, club members).  
  - Managing collections like course codes or attendance records.

---

**Algorithm**

1. Finding Common Elements (Intersection)
   
This uses the "Intersection" operation to find items that exist in all participating groups.

Step 1: Define multiple sets (e.g., student1, student2, student3) containing list of subjects.

Step 2: Apply the intersection operator (&) between all sets.

Step 3: The result is a new set containing only the elements that appear in every original set.

Step 4: Display the resulting "Common Subjects."

---

2. Club Memberships (Intersection & Symmetric Difference)
   
This algorithm handles two different logic paths for comparing two groups.

For "Both Clubs" (Intersection):

Step 1: Use the intersection operator (&) on the cricket and football sets.

Step 2: This identifies members belonging to both sets simultaneously.

For "Only One Club" (Symmetric Difference):

Step 1: Use the symmetric difference operator (^) on the two sets.

Step 2: This identifies members who are in Cricket OR Football, but not both.

Step 3: Display the results for both operations.

---

3. Identifying Missing Items (Difference)
   
This uses the "Set Difference" to find what is left over after removing a known group from a master list.

Step 1: Define a "Universal" set containing all possible items (e.g., all_students).

Step 2: Define a subset of items that are currently accounted for (e.g., present_students).

Step 3: Use the subtraction operator (-) to subtract the subset from the universal set.

absent_students = all_students - present_students

Step 4: The resulting set contains only the items present in the first set but not the second.

---

4. Discarding an Item from a Set
   
This algorithm focuses on safely removing a specific element without causing an error if the element isn't there.

Step 1: Initialize a set (e.g., course_codes) with predefined elements.

Step 2: Identify the specific element to be removed (e.g., discontinued_course).

Step 3: Use the .discard() method on the set.

Note: Unlike .remove(), .discard() will not raise a KeyError if the item is missing.

Step 4: Output the updated set to verify the removal.

---

**Conclusion**

The experiment demonstrates that **Python sets** are powerful tools for handling collections of unique, unordered data. They support efficient mathematical operations like union, intersection, and difference, making them useful in data analysis and management tasks. **Frozensets** further ensure immutability when fixed collections are required. Overall, sets simplify problems involving duplicates, membership testing, and group comparisons.  

---
