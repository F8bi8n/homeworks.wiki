```
Author: FabianKuon
Branch: feature/Fortune-Teller
Commit: ca0ce079d1e513ab92cb0cbf211ff5a65c5529e2
```
# Test results
| Homework Name | Task Name | Test Name | Result |
|---|---|---|:---:|
| Example homework | Example task | Ls output test | ✅ |
|  | Copy of the example (fill me) | Ls output test | ✅ |
| Homework 2 | Fortune teller | Build succeeded | ✅ |
|  |  | Fortune telling checks out for you in spring | ❌ |
|  |  | Fortune telling checks out for me in autumn | ❌ |

# Encountered errors

<details><summary><b>Homework 2 | Fortune teller | Fortune telling checks out for you in spring</b></summary>

**`stderr`**
```apiblueprint
Given input: ''
Your output 'Welcome to the fortune teller program!
Please enter your name:
Please enter the time of year when you were born:
(pick from 'spring', 'summer', 'autumn', 'winter')
Please enter an adjective:
Please enter another adjective:
You, the clever STL guru that finds errors quicker than the compiler'
Expected output: 'Welcome to the fortune teller program!
Please enter your name:
Please enter the time of year when you were born:
(pick from 'spring', 'summer', 'autumn', 'winter')
Please enter an adjective:
Please enter another adjective:

Here is your description:
You, the clever STL guru that eats UB for breakfast'
```

**`stdout`**
```
Welcome to the fortune teller program!
Please enter your name:
Please enter the time of year when you were born:
(pick from 'spring', 'summer', 'autumn', 'winter')
Please enter an adjective:
Please enter another adjective:
You, the clever STL guru that finds errors quicker than the compiler 

```

--------

</details>


<details><summary><b>Homework 2 | Fortune teller | Fortune telling checks out for me in autumn</b></summary>

**`stderr`**
```apiblueprint
Given input: ''
Your output 'Welcome to the fortune teller program!
Please enter your name:
Please enter the time of year when you were born:
(pick from 'spring', 'summer', 'autumn', 'winter')
Please enter an adjective:
Please enter another adjective:
I, the clever coding beast that finds errors quicker than the compiler'
Expected output: 'Welcome to the fortune teller program!
Please enter your name:
Please enter the time of year when you were born:
(pick from 'spring', 'summer', 'autumn', 'winter')
Please enter an adjective:
Please enter another adjective:

Here is your description:
I, the clever coding beast that finds errors quicker than the compiler'
```

**`stdout`**
```
Welcome to the fortune teller program!
Please enter your name:
Please enter the time of year when you were born:
(pick from 'spring', 'summer', 'autumn', 'winter')
Please enter an adjective:
Please enter another adjective:
I, the clever coding beast that finds errors quicker than the compiler 

```

--------

</details>

--------
With ❤️ from Homework Bot 🤖
