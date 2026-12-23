# Arquitetura

## Visão geral

```
+--------------------------------------------------------------------+
|                         APLICATIVOS                                |
|  Arquivos | Configurações | Notas | Monitor                        |
+--------------------------------------------------------------------+
|                     INTERFACE GRÁFICA (UI)                         |
|  Janelas | Área de trabalho | Barra de tarefas | Notificações      |
|  Calendário | Cursor | Temas                                       |
+--------------------------------------------------------------------+
|                  BIBLIOTECA GRÁFICA E FONTE                        |
|  Superfícies | retângulos | gradientes | texto | sombras            |
+--------------------------------------------------------------------+
|                   CHAMADAS DE SISTEMA (int 0x80)                   |
+--------------------------------------------------------------------+
|                             NÚCLEO                                 |
|  Processos | Memória | VFS/MAFS | Drivers | Interrupções            |
+--------------------------------------------------------------------+
|                  ARQUITETURA x86_64 (GDT/IDT/PIC/PIT)              |
+--------------------------------------------------------------------+
|                   CARREGADOR DE INICIALIZAÇÃO                      |
|  Estágio 1 (512 B) -> Estágio 2 (BIOS, VBE, modo longo)             |
+--------------------------------------------------------------------+
|                        BIOS / HARDWARE VIRTUAL                     |
+--------------------------------------------------------------------+
```

O núcleo é compilado de forma livre (`-ffreestanding -nostdlib`), sem biblioteca padrão do C e sem bibliotecas externas.

## Inicialização

1. A **BIOS** carrega o estágio 1 a partir da ISO (El Torito, sem emulação).
2. O **Estágio 1** (`boot/estagio1.asm`, 512 bytes) passa o controle para o estágio 2 em `0x7E00`.
3. O **Estágio 2** (`boot/estagio2.asm`):
   - habilita a linha A20 e o modo "unreal";
   - obtém o mapa de memória (INT 15h, E820) em `0x5004`;
   - localiza o núcleo pela assinatura `COSK` e o copia para `0x100000` (1 MiB);
   - configura o modo VBE com framebuffer linear de 32 bits;
   - monta tabelas de páginas de identidade (4 GiB), entra em modo longo e salta para `0x100000`, passando a informação de inicialização em `RDI`.

### Layout de memória baixa (carregador)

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
| `0x100000` | núcleo do ChaOS |

A estrutura entregue ao núcleo (`kernel/informacao_boot.h`) contém framebuffer, resolução, pitch, bits por pixel, mapa de memória e tamanho do núcleo.

## Núcleo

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
- Escalonamento **cooperativo** (round-robin): tarefas cedem com `escalonar()`; a interface cede a cada iteração do laço.
- Troca de contexto em assembly (`troca.asm`).

### Drivers (`kernel/drivers/`)
- **Vídeo**: framebuffer VBE + buffer traseiro + apresentação (tela inteira ou região).
- **Teclado PS/2** (IRQ1): set 1, shift/ctrl/alt/caps, teclas estendidas, fila circular de eventos.
- **Mouse PS/2** (IRQ12): pacotes de 3 bytes, botões, fila de eventos, calibração/limites de tela.
- **RTC**: hora/data do CMOS (BCD, 12/24h).
- **Serial COM1**: diagnóstico/depuração.

### Biblioteca (`kernel/lib/`)
Implementações próprias de texto, memória e formatação (`printf` sem dependências).

### Chamadas de sistema
A porta `int 0x80` (vetor 128) é despachada pelo núcleo.
