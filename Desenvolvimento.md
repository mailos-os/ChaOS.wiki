# Desenvolvimento

## Dependências

- Linux x86_64.
- `gcc`, `ld`, `nasm`, `make`, `xorriso`, `python3`, `qemu-system-x86_64`.
- Verificação: `scripts/verificar_dependencias.sh`.
- Instalação local (sem sudo): `scripts/instalar_dependencias.sh` (extrai em `.ferramentas/prefixo`).

## Compilação

```bash
make bibliotecas  # bibliotecas do sistema (.bib)
make usuario      # espaço do usuário + aplicativos .mai
make aplicativos  # apenas os aplicativos standalone (.mai)
make nucleo       # apenas o núcleo (build/nucleo.bin)
make iso          # ISO inicializável (ChaOS-Mailos-v0.1.iso na raiz)
make tudo         # compila tudo e gera a ISO
make limpar       # remove build/ e a ISO
```

Fluxo (3 pilares):
1. `ferramentas/gerar_tema.py` gera `build/tema_gerado.h` a partir de `configuracao/identidade.json`.
2. **Bibliotecas do sistema**: módulos do sistema são empacotados como bibliotecas próprias (`.bib`) em `build/bibliotecas/` (ex.: `texto.bib`, `formatar.bib`, `drivers.bib`, `memoria.bib`, `processos.bib`, `sistema_arquivos.bib`, `arquitetura.bib`, `syscall.bib`) e ligados no núcleo/espaço do usuário.
3. **Espaço do usuário** (`usuario/`): compilado e ligado separadamente em `0x400000` (`usuario/link.ld`), gerando `build/usuario/init.bin` (carimbado com assinatura `CUSI`).
4. **Núcleo** (`kernel/`): compilado em `build/`, ligado em `0x100000` (`kernel/ligacao.ld`) e convertido para binário plano (sem embutir o espaço do usuário).
5. `ferramentas/carimbar_cabecalho.py` grava o tamanho no cabeçalho do núcleo.
6. **Bootloader**: estágio 1 e 2 montados com `nasm`.
7. `xorriso` gera a ISO El Torito com os arquivos separados: `chaos-arranque.mailos` (boot), `chaos-nucleo.mailos` (núcleo), `chaos-interface.mailos` (espaço do usuário), a pasta `bibliotecas/` com as bibliotecas do sistema (`.bib`) e a pasta `aplicativos/` com cada app como executável separado (`.mai`).

## Execução

```bash
./scripts/executar.sh
```

- Com ambiente gráfico abre a janela do QEMU; sem janela usa `-display none` e mostra a saída serial.
- No VS Code: **Ctrl+Shift+B** (reconstrói do zero, gera a ISO e abre o QEMU).

## Depuração

```bash
scripts/depurar.sh
# em outro terminal:
gdb build/nucleo.elf -ex 'target remote :1234'
```

Mensagens de diagnóstico saem pela serial COM1 (`serial_printf`).

## Teste automatizado da interface

```bash
python3 ferramentas/testar_interface.py
```

Inicia o QEMU sem janela, injeta mouse/teclado via QMP e salva capturas em `build/capturas/`.

## Criar um aplicativo (espaço do usuário)

1. Criar `usuario/ui/apps/meu_app.c` implementando `aplicativo_t` (id, nome, descricao, icone, iniciar, desenhar, evento).
2. Declarar em `usuario/ui/apps/apps.h`.
3. Registrar em `usuario/ui/apps/registro.c`.
4. (Opcional, para executável standalone) criar `usuario/launchers/meu_app.c` e adicionar o nome em `APPS` no `Makefile`.
5. Recompilar (`make`).

> Os apps rodam no espaço do usuário e acessam o núcleo apenas por syscalls (através dos shims em `usuario/`). Cada app também pode ser empacotado como executável standalone `.mai` em `aplicativos/` na ISO.
