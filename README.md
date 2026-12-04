# C++ Modules 00–04 · 42 Istanbul

My solutions to the first five C++ modules of the 42 curriculum: a step-by-step path from C to object-oriented C++98.

## Modules

| Module | Topics | Exercises |
|---|---|---|
| **CPP00** | Namespaces, classes, member functions, stdio streams, initialization lists, `static`, `const` | `megaphone`, `PhoneBook` (fixed-size contact list) |
| **CPP01** | Memory allocation (stack vs heap), pointers to members, references, `switch` | `Zombie` / `zombieHorde`, `HumanA` / `HumanB` with `Weapon`, file string replacer, `Harl` log levels with pointers to member functions |
| **CPP02** | Ad-hoc polymorphism, operator overloading, Orthodox Canonical Form | `Fixed` — fixed-point number class with comparison and arithmetic operators |
| **CPP03** | Inheritance | `ClapTrap` → `ScavTrap` → `FragTrap` |
| **CPP04** | Subtype polymorphism, abstract classes, deep copy | `Animal` / `Dog` / `Cat` with a `Brain`, `WrongAnimal`, abstract `AAnimal` |

## Build & run

Every exercise has its own `Makefile` and compiles with `c++ -Wall -Wextra -Werror -std=c++98`.

```bash
cd cpp02/ex02
make
./<program_name>
```

## What I practiced

- Orthodox Canonical Form: default constructor, copy constructor, copy assignment operator, destructor
- Ownership and deep copies (no leaks, no double frees)
- Virtual functions, virtual destructors and abstract base classes
- Writing small, testable `main.cpp` drivers for each class
