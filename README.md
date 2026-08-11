# Low-Level Graphics in C: Efeito de Fogo do DOOM com SDL3

Um projeto em C voltado para o estudo de computação gráfica de baixo nível, implementando um *framebuffer* de software personalizado e o clássico algoritmo do efeito de fogo do **DOOM**, utilizando a  biblioteca **SDL3**.

---

## 🚀 Sobre o Projeto

O objetivo deste projeto é manipular diretamente pixels em um buffer de memória (`framebuffer`) e renderizá-los em uma janela gráfica usando texturas do SDL3. O efeito principal simula chamas realistas através de um sistema de propagação de calor baseado em uma paleta fixa de 37 cores.

### Principais Características:
* **Framebuffer de Software**: Manipulação direta de pixels na resolução de $320 \times 200$.
* **Efeito de Fogo do DOOM**: Algoritmo clássico de propagação de chamas com decaimento randômico (`decay`).
* **SDL3 Integration**: Utilização das novas APIs do SDL3 para criação de janelas, renderização e gerenciamento de texturas com escala `NEAREST` (pixel art nítido).
* **Controle de Taxa de Quadros (FPS)**: Sincronização manual do loop principal para manter a estabilidade em 60 FPS.

---

## 🛠️ Tecnologias e Requisitos

Para compilar e executar este projeto, você precisará de:
* Um compilador C (GCC, Clang ou MSVC)
* **CMake** (Sistema de build)
* **vcpkg** (Gerenciador de dependências para o SDL3)
* Biblioteca **SDL3**

---

## 📂 Estrutura do Projeto

```text
Low-Level-Graphics-in-C/
│
├── .gitignore
├── CMakeLists.txt
├── vcpkg.json
└── sdl-framebuffer/
    └── main.c          # Código-fonte principal com a lógica do framebuffer e fogo