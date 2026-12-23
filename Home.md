# ChaOS (Mailos)

**ChaOS** (codinome **Mailos**) é um sistema operacional experimental de 64 bits, feito do zero em C e Assembly, com interface gráfica própria e tudo em português.

- **Versão:** v0.1 - Compilação 0.5.2026

## O que o sistema tem

- **Boot por ISO** (El Torito, sem emulação): carregador próprio em dois estágios que sobe o núcleo em modo longo (x86_64).
- **Kernel próprio**: GDT/IDT, PIC, PIT (100 Hz), exceções, IRQs e chamada de sistema (`int 0x80`).
- **Memória**: gerenciador de páginas físicas (bitmap), alocador do núcleo (monte) e paginação de 4 níveis (páginas de 2 MiB), com o framebuffer mapeado como não cacheável.
- **Processos**: PCB, lista circular e escalonamento cooperativo (round-robin) com troca de contexto em assembly.
- **Sistema de arquivos MAFS**: sistema de arquivos próprio montado em um volume de 1 MiB em RAM (sem disco), com VFS por caminhos (`/usuario/notas/...`).
- **Drivers**: vídeo VBE (framebuffer 32 bits, buffer duplo), teclado PS/2, mouse PS/2, RTC (CMOS) e serial COM1.
- **Interface gráfica**: área de trabalho, janelas, barra de tarefas no topo, cursor próprio, notificações, calendário e tema Floresta.
- **Aplicativos**: Arquivos, Notas, Configurações e Monitor do Sistema.
- **100% em RAM**: não há driver de disco; o MAFS roda em memória.

## Páginas

- [Arquitetura](Arquitetura)
- [Interface](Interface)
- [Aplicativos](Aplicativos)
- [Sistema de arquivos](Sistema-de-arquivos)
- [Desenvolvimento](Desenvolvimento)
- [Identidade visual](Identidade-visual)
