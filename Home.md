```
Author: FabianKuon
Branch: homework4
Commit: bed9b58a1a7892d9f9425033b7c14a88193c1737
```
# Test results
| Homework Name | Task Name | Test Name | Result |
|---|---|---|:---:|
| Example homework | Example task | Ls output test | ✅ |
|  | Copy of the example (fill me) | Ls output test | ✅ |
| Homework 2 | Fortune teller | Build binary | ✅ |
|  |  | Fortune telling checks out for you in spring | ✅ |
|  |  | Fortune telling checks out for me in autumn | ✅ |
| Homework 3 | Guessing game | Build binary | ✅ |
|  |  | Guess 1 out of 1 numbers | ❌ |
| Homework 4 | Strings processing library | Configure CMake | ❌ |
|  | Strings processing binaries | Configure CMake | ❌ |

# Encountered errors

<details><summary><b>Homework 3 | Guessing game | Guess 1 out of 1 numbers</b></summary>


**`Status code`** 13

**`Input`**
```
echo 1 1 1 | ./guessing_game
```

**`Output mismatch`**
```diff
--- Actual output

+++ Expected output

@@ -1,6 +1,6 @@

 Welcome to the GUESSING GAME!
 I will generate a number and you will guess it!
-Please provide the smallest number: 
-Please provide the largest number: 
+Please provide the smallest number:
+Please provide the largest number:
 I've generated a number. Try to guess it!
 Please provide the next guess: You've done it! You guessed the number 1 in 1 guesses!

```

**`stdout`**
```
Welcome to the GUESSING GAME!
I will generate a number and you will guess it!
Please provide the smallest number: 
Please provide the largest number: 
I've generated a number. Try to guess it!
Please provide the next guess: You've done it! You guessed the number 1 in 1 guesses!
```


--------

</details>


<details><summary><b>Homework 4 | Strings processing library | Configure CMake</b></summary>


**`Status code`** 1

**`stderr`**
```css
CMake Error at CMakeLists.txt:19 (include):
  include could not find requested file:

    cmake/UpdateSubmodules.cmake


CMake Error at external/CMakeLists.txt:2 (add_subdirectory):
  The source directory

    /tmp/homework_checker/no_strings_attached_592dab5307321edc200a221db799e9f1/external/googletest

  does not contain a CMakeLists.txt file.



```

**`stdout`**
```
-- The CXX compiler identification is GNU 11.3.0
-- Detecting CXX compiler ABI info
-- Detecting CXX compiler ABI info - done
-- Check for working CXX compiler: /usr/bin/c++ - skipped
-- Detecting CXX compile features
-- Detecting CXX compile features - done
-- CMAKE_BUILD_TYPE: Release
-- Configuring incomplete, errors occurred!
See also "/tmp/homework_checker/no_strings_attached_592dab5307321edc200a221db799e9f1/build/CMakeFiles/CMakeOutput.log".

```


--------

</details>


<details><summary><b>Homework 4 | Strings processing binaries | Configure CMake</b></summary>


**`Status code`** 1

**`stderr`**
```css
CMake Error at CMakeLists.txt:19 (include):
  include could not find requested file:

    cmake/UpdateSubmodules.cmake


CMake Error at external/CMakeLists.txt:2 (add_subdirectory):
  The source directory

    /tmp/homework_checker/no_strings_attached_592dab5307321edc200a221db799e9f1/external/googletest

  does not contain a CMakeLists.txt file.



```

**`stdout`**
```
-- The CXX compiler identification is GNU 11.3.0
-- Detecting CXX compiler ABI info
-- Detecting CXX compiler ABI info - done
-- Check for working CXX compiler: /usr/bin/c++ - skipped
-- Detecting CXX compile features
-- Detecting CXX compile features - done
-- CMAKE_BUILD_TYPE: Release
-- Configuring incomplete, errors occurred!
See also "/tmp/homework_checker/no_strings_attached_592dab5307321edc200a221db799e9f1/build/CMakeFiles/CMakeOutput.log".

```


--------

</details>

--------
With ❤️ from Homework Bot 🤖
