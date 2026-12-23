# Arquitetura

## Visão geral (3 pilares)

```
+--------------------------------------------------------------------+
|                    ESPAÇO DO USUÁRIO (init.mailos)                 |
|  Interface gráfica | Janelas | Apps | Tema | Fonte | Ícones        |
|  (processo separado, fora do núcleo)                              |
+--------------------------- INT 0x80 -------------------------------+
|                             NÚCLEO                                 |
|  Syscalls | Processos | Memória | VFS/MAFS | Drivers | IRQs         |
+--------------------------------------------------------------------+
|                  ARQUITETURA x86_64 (GDT/IDT/PIC/PIT)              |
+--------------------------------------------------------------------+
|                   CARREGADOR DE INICIALIZAÇÃO                      |
|  Estágio 1 (512 B) -> Estágio 2 (BIOS, VBE, modo longo)             |
+--------------------------------------------------------------------+
|                        BIOS / HARDWARE VIRTUAL                     |
+--------------------------------------------------------------------+
```

- **Pilar 1 — Bootloader** (`boot/`): carrega o núcleo.
- **Pilar 2 — Núcleo** (`kernel/`): hardware, memória, drivers, VFS, processos e chamadas de sistema.
- **Pilar 3 — Espaço do usuário** (`usuario/`): interface gráfica e aplicativos, compilados como binário separado (`build/usuario/init.bin`), publicado na ISO como `chaos-interface.mailos`, carregado pelo bootloader e iniciado pelo núcleo, comunicando-se **apenas por syscalls** (`int 0x80`).

O núcleo e o espaço do usuário são compilados de forma livre (`-ffreestanding -nostdlib`), sem biblioteca padrão do C e sem bibliotecas externas. O código comum fica em **bibliotecas próprias do sistema** (empacotadas como `.bib`) e é ligado no núcleo e no espaço do usuário.

## Bibliotecas do sistema (`.bib`)

Bibliotecas próprias do ChaOS, empacotadas como `.bib` e distribuídas na ISO na pasta `bibliotecas/`:

| Biblioteca | Arquivo (ISO) | Fonte | Função |
|------------|---------------|-------|--------|
| **texto** | `bibliotecas/texto.bib` | `kernel/lib/` | Manipulação de texto/memória (strings, cópia, comparação, etc.) |
| **formatar** | `bibliotecas/formatar.bib` | `kernel/lib/` | Formatação de texto (saída formatada estilo printf) |
| **arquitetura** | `bibliotecas/arquitetura.bib` | `kernel/arquitetura/` | GDT, IDT/ISR, PIC e temporizador (PIT) |
| **drivers** | `bibliotecas/drivers.bib` | `kernel/drivers/` | Drivers (vídeo, teclado, mouse, RTC, serial) |
| **memoria** | `bibliotecas/memoria.bib` | `kernel/memoria/` | Páginas físicas, monte/heap e paginação |
| **processos** | `bibliotecas/processos.bib` | `kernel/processos/` | Processos, escalonamento e troca de contexto |
| **sistema_arquivos** | `bibliotecas/sistema_arquivos.bib` | `kernel/sistema_arquivos/` | MAFS e VFS |
| **syscall** | `bibliotecas/syscall.bib` | `kernel/syscall.c` | Chamadas de sistema (`int 0x80`) |

As bibliotecas são ligadas estaticamente na compilação (artefatos `.bib` em `build/bibliotecas/`) e também publicadas na ISO em `bibliotecas/`.

## Inicialização

1. A **BIOS** carrega o estágio 1 a partir da ISO (El Torito, sem emulação, com *boot information table*). A ISO também é **híbrida para USB** (MBR no system area), permitindo boot por pendrive em BIOS/Legacy.
2. O **Estágio 1** (`boot/estagio1.asm`, 512 bytes) detecta se o estágio 2 já foi carregado pela BIOS (boot por CD/El Torito) ou, no boot por USB/HDD, carrega o restante do bootloader via INT 13h/AH=42h (LBA) usando a *boot information table*; depois passa o controle para o estágio 2 em `0x7E00`.
3. O **Estágio 2** (`boot/estagio2.asm`):
   - habilita a linha A20 e o modo "unreal";
   - obtém o mapa de memória (INT 15h, E820) em `0x5004`;
   - localiza o núcleo pela assinatura `COSK` e o copia para `0x100000` (1 MiB);
   - configura o modo VBE com framebuffer linear de 32 bits;
   - monta tabelas de páginas de identidade (4 GiB), entra em modo longo e salta para `0x100000`, passando a informação de inicialização em `RDI`.
4. O **Núcleo** (`kernel/nucleo.c`) inicializa GDT/IDT/PIT, memória, drivers, VFS e processos, habilita interrupções e então transfere o controle ao espaço do usuário já carregado pelo bootloader em `0x400000`.
5. O **Init do espaço do usuário** (`usuario/init.c`) inicializa o acesso ao framebuffer via syscall e executa a interface gráfica.

### Layout de memória

| Endereço | Uso |
|----------|-----|
| `0x2000` | estrutura do controlador VBE |
| `0x4000` | informação do modo VBE |
| `0x5000` | quantidade de entradas do mapa de memória |
| `0x5004` | entradas do mapa (24 bytes cada) |
| `0x6000` | informação de inicialização do núcleo |
| `0x7C00` | estágio 1 |
| `0x7E00` | estágio 2 |
| `0x10000` | buffer de transferência (64 KiB) |
| `0x70000` | tabelas de páginas do carregador |
| `0x90000` | pilha inicial em modo longo |
| `0x100000` | núcleo do ChaOS (pilar 2) |
| `0x400000` | espaço do usuário / init (pilar 3) |

A estrutura entregue ao núcleo (`kernel/informacao_boot.h`) contém framebuffer, resolução, pitch, bits por pixel, mapa de memória e tamanho do núcleo.

## Núcleo (pilar 2)

### Arquitetura (`kernel/arquitetura/`)
- **GDT**: descritores nulo, código/dados do núcleo e código/dados de usuário (anel 3) reservados.
- **IDT**: 256 vetores (exceções 0-31, IRQs 32-47, syscall 128). Stubs em assembly salvam registradores e chamam o tratador em C.
- **PIC 8259** remapeado para 32-47.
- **PIT** a 100 Hz: base de tiques, uptime e animações.

### Memória (`kernel/memoria/`)
- **FPM** (`fpm.c`): páginas físicas de 4 KiB por bitmap (até 1 GiB), com base no mapa E820; região do núcleo reservada.
- **Monte** (`monte.c`): alocador do núcleo (primeiro ajuste, divisão/junção de blocos), cresce pedindo páginas ao FPM.
- **Paginação** (`paginacao.c`): tabelas de 4 níveis com páginas de 2 MiB; framebuffer mapeado como não cacheável (PCD/PWT).

### Processos (`kernel/processos/`)
- PCB com `rsp`, PID, nome, estado, pilha e próximo.
- Lista circular de processos.
- Escalonamento **cooperativo** (round-robin): tarefas cedem com `escalonar()`; o espaço do usuário cede via syscall `SYS_CEDER`.
- Troca de contexto em assembly (`troca.asm`).

### Drivers (`kernel/drivers/`)
- **Vídeo**: framebuffer VBE + buffer traseiro + apresentação (tela inteira ou região). O núcleo expõe o buffer via syscall; o desenho acontece no espaço do usuário.
- **Teclado PS/2** (IRQ1): set 1, shift/ctrl/alt/caps, teclas estendidas, fila circular de eventos.
- **Mouse PS/2** (IRQ12): pacotes de 3 bytes, botões, fila de eventos, calibração/limites de tela.
- **RTC**: hora/data do CMOS (BCD, 12/24h).
- **Serial COM1**: diagnóstico/depuração.

### Bibliotecas (`kernel/lib/`)
Implementações próprias de texto, memória e formatação (`printf` sem dependências), compartilhadas também com o espaço do usuário. Na compilação são empacotadas como bibliotecas do sistema (`.bib`) e também ficam disponíveis na ISO em `bibliotecas/`.

## Espaço do usuário (pilar 3)

- Código em `usuario/`, compilado e ligado separadamente (`usuario/link.ld`, base `0x400000`).
- Ponto de entrada: `usuario/cabecalho.S` → `usuario/inicio.S` → `usuario_main()` (`usuario/init.c`).
- Binário final: `build/usuario/init.bin`, incluído na ISO como arquivo separado `chaos-interface.mailos` (não embutido no núcleo).
- O bootloader localiza o binário pela assinatura `CUSI` e o carrega em `0x400000`; o núcleo apenas transfere o controle.
- Contém a interface gráfica (`usuario/ui/`) e shims de acesso ao núcleo (`usuario/drivers/`, `usuario/memoria/`, `usuario/sistema_arquivos/`, `usuario/arquitetura/`, `usuario/processos/`).
- Os shims chamam o núcleo via `int 0x80` (ver `usuario/lib/sys.h` e `compartilhado/syscalls.h`).
- Cada aplicativo também é gerado como executável standalone separado (`.mai`) em `build/aplicativos/` e publicado na ISO em `aplicativos/` (ex.: `arquivos.mai`, `notas.mai`, `configuracoes.mai`, `monitor.mai`).

## Chamadas de sistema

A fronteira núcleo ↔ espaço do usuário é feita por `int 0x80` (vetor 128).
- Convenção: `rax` = número, `rdi/rsi/rdx/r10/r8` = argumentos, retorno em `rax`.
- Números definidos em `compartilhado/syscalls.h`.

Principais grupos:
- **Controle**: `SYS_SAIR`, `SYS_CEDER`, `SYS_ESPERAR_MS`, `SYS_TEMPO_MS`, `SYS_REINICIAR`, `SYS_DESLIGAR`
- **Vídeo**: `SYS_FB_INFO`, `SYS_FB_APRESENTAR`, `SYS_FB_APRESENTAR_REGIAO`
- **Entrada**: `SYS_TECLADO_LER`, `SYS_MOUSE_LER/ESTADO/SENSIBILIDADE`
- **Memória**: `SYS_ALOCAR`, `SYS_LIBERAR`
- **VFS**: `SYS_VFS_CRIAR/LER/ESCREVER/LISTAR/EXISTE/REMOVER/MOVER/RENOMEAR`
- **Sistema/RTC**: `SYS_RTC_OBTER/SEGUNDO`, `SYS_SISTEMA_INFO`, `SYS_PROC_INFO`

> Nota: nesta etapa inicial o espaço do usuário ainda executa em anel 0 (mesmo espaço de endereçamento), mas a separação de binário e a interface exclusiva por syscalls já estão estabelecidas. A migração para anel 3 (GDT/TSS/paginação por processo) é o próximo passo natural.
