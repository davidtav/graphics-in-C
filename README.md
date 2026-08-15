# Low-Level Graphics in C: Efeito de Fogo do DOOM com SDL3

Um projeto em C voltado para o estudo de computação gráfica de baixo nível, implementando um *framebuffer* de software personalizado e o clássico algoritmo do efeito de fogo do **DOOM**, utilizando a biblioteca **SDL3**.

---

## 🚀 Sobre o Projeto

O objetivo deste projeto é manipular diretamente pixels em um buffer de memória (`framebuffer`) e renderizá-los em uma janela gráfica usando texturas do SDL3. O efeito principal simula chamas realistas através de um sistema de propagação de calor baseado em uma paleta fixa de 37 cores.

### Principais Características:
* **Framebuffer de Software**: Manipulação direta de pixels na resolução de 320x200.
* **Efeito de Fogo do DOOM**: Algoritmo clássico de propagação de chamas com decaimento randômico (`decay`).
* **SDL3 Integration**: Utilização das APIs do SDL3 para criação de janelas, renderização e gerenciamento de texturas com escala `NEAREST`.
* **Controle de FPS**: Sincronização manual do loop principal para 60 FPS.

---

## 🛠️ Requisitos

Para compilar, você precisará de:
1. **Compilador C**:
   - **Linux**: GCC (ou Clang) e `build-essential`.
   - **Windows**: Visual Studio (MSVC) ou MinGW-w64.
2. **CMake**: Versão 3.20 ou superior.
3. **vcpkg**: Gerenciador de dependências (para baixar o SDL3 automaticamente).

---

## ⚙️ Como Compilar

Este projeto utiliza o modo *manifest* do vcpkg, o que facilita a instalação das dependências.

### Opção 1: Via VS Code (Recomendado)
1. Instale a extensão **CMake Tools** no VS Code.
2. Ao abrir a pasta do projeto, o CMake detectará o arquivo `CMakeLists.txt`.
3. Certifique-se de configurar a variável `CMAKE_TOOLCHAIN_FILE` no seu kit do CMake. Ela deve apontar para o arquivo `vcpkg.cmake` no seu diretório do vcpkg.
   - *Exemplo Linux:* `~/vcpkg/scripts/buildsystems/vcpkg.cmake`
   - *Exemplo Windows:* `C:/vcpkg/scripts/buildsystems/vcpkg.cmake`
4. Clique em **Build** na barra de status inferior.

### Opção 2: Via Terminal (Linux/Windows)

**Linux:**
```bash
# Na pasta do projeto:
cmake -B build -S . -DCMAKE_TOOLCHAIN_FILE=/caminho/para/seu/vcpkg/scripts/buildsystems/vcpkg.cmake
cmake --build build
./build/main
```
**Windows:**
```bash
# Na pasta do projeto:
cmake -B build -S . -DCMAKE_TOOLCHAIN_FILE=C:/caminho/para/seu/vcpkg/scripts/buildsystems/vcpkg.cmake
cmake --build build
./build/Debug/main.exe
```
**📂 Estrutura do Projeto**

```bash
Low-Level-Graphics-in-C/
│
├── .gitignore
├── CMakeLists.txt
├── vcpkg.json          # Manifesto de dependências (SDL3)
└── sdl-framebuffer/
    └── main.c          # Código-fonte do framebuffer e efeito de fogo
```
