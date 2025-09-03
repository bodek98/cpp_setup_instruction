# Instrukcja konfiguracji nowego projektu C++ (Clang + Ninja + CMake + VSCode)

Poniżej krok po kroku jak skonfigurować nowy projekt na Windows (działa też na Linux/Mac, tylko instalacja narzędzi może się różnić).

---

## 1. **Instalacja narzędzi**

1. **CMake**

   - Pobierz ze strony: [cmake.org/download](https://cmake.org/download/)
   - Zainstaluj, dodaj do PATH

2. **Clang/LLVM**

   - Pobierz ze strony: [llvm.org/downloads](https://llvm.org/downloads/)
   - Zainstaluj, dodaj do PATH

3. **Ninja**

   - Pobierz z: [github.com/ninja-build/ninja/releases](https://github.com/ninja-build/ninja/releases)
   - Wypakuj `ninja.exe`, dodaj do PATH

4. **VS Code**
   - Zainstaluj z: [code.visualstudio.com](https://code.visualstudio.com)
   - Dodaj rozszerzenia:
     - **clangd**
     - **CMake Tools**
     - **Clang-Format** (opcjonalnie do formatowania kodu)
     - **C/C++ Extension pack** (wyłącz intellisense -> "C_Cpp.intelliSenseEngine": "Disabled" w ustawieniach vsc w celu uniknięcia kolizji)

---

## 2. **Stwórz katalog projektu i pliki**

```
my_project/
 ├── CMakeLists.txt
 ├── main.cpp
 ├── .clang-format        # opcjonalnie
 └── .gitignore
```

**Przykładowy CMakeLists.txt:**

```cmake
cmake_minimum_required(VERSION 3.10)
project(MyProject)
set(CMAKE_CXX_STANDARD 17)
add_compile_options(-Wall -Wextra)
add_executable(my_project main.cpp)
```

**Przykładowy main.cpp:**

```cpp
#include <iostream>
int main() {
    std::cout << "Hello, Clang & Ninja!" << std::endl;
    return 0;
}
```

**Przykładowy .gitignore:**

(wygeneruj np. z https://www.toptal.com/developers/gitignore lub użyj gotowego z pliku)

**Przykładowy .clang-format:**

```clang
BasedOnStyle: Google
IndentWidth: 4
ColumnLimit: 100
```

---

## 3. **Wstępna konfiguracja projektu**

1. Otwórz terminal w katalogu projektu.
2. Wykonaj:
   ```cmake
   cmake -S . -B build -G Ninja -DCMAKE_C_COMPILER=clang -DCMAKE_CXX_COMPILER=clang++ -DCMAKE_EXPORT_COMPILE_COMMANDS=ON
   ```
   - Tworzy katalog `build/` i plik `compile_commands.json` (dla clangd).

---

## 4. **Budowanie projektu**

1. W terminalu:
   ```sh
   cmake --build build
   ```
2. Uruchom program:
   ```sh
   ./build/my_project.exe
   ```

---

## 5. **Konfiguracja VS Code**

- Otwórz projekt w VS Code.
- Upewnij się, że clangd widzi plik `compile_commands.json` (jeśli nie, skopiuj z `build/` do głównego katalogu).
- Możesz dodać globalny plik `.clangd` w głównym katalogu projektu z flagami:
  ```yaml
  CompileFlags:
    Add: [-Wall, -Wextra]
  ```
- Kod będzie automatycznie lintowany przez clangd.

---

## 6. **Formatowanie kodu**

- Użyj rozszerzenia Clang-Format w VS Code, albo ręcznie:
  ```sh
  clang-format -i main.cpp
  ```

---

## 7. **Debugowanie**

- Zainstaluj GDB (np. przez MSYS2 lub LLVM).
- Dodaj plik `.vscode/launch.json` do konfiguracji debuggera (szczegóły w razie potrzeby).

---

## 8. **Dodanie do repozytorium git**

1. Zainicjuj repozytorium:
   ```sh
   git init
   ```
2. Dodaj pliki i pierwszy commit:
   ```sh
   git add .
   git commit -m "Initial project setup"
   ```

---

## **Skrót checklisty**

- [ ] Zainstaluj: CMake, Clang, Ninja, VS Code, clangd
- [ ] Stwórz katalog projektu i wymagane pliki (`CMakeLists.txt`, `main.cpp`, `.gitignore`)
- [ ] Dodaj opcje kompilatora w CMake (`add_compile_options`)
- [ ] Skonfiguruj projekt przez `cmake ...`
- [ ] Zbuduj i uruchom
- [ ] Skonfiguruj lintowanie/formatowanie kodu
- [ ] (Opcjonalnie) skonfiguruj debugowanie
- [ ] Dodaj do git

---
