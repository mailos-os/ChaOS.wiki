# Desenvolvimento

## Dependências

- Linux x86_64.
- `gcc`, `ld`, `nasm`, `make`, `xorriso`, `python3`, `qemu-system-x86_64`.
- Verificação: `scripts/verificar_dependencias.sh`.
- Instalação local (sem sudo): `scripts/instalar_dependencias.sh` (extrai em `.ferramentas/prefixo`).

## Compilação

```bash
make nucleo   # apenas o núcleo (build/nucleo.bin)
make iso      # ISO inicializável (ChaOS-Mailos-v0.1.iso na raiz)
make tudo     # compila e gera a ISO
make limpar   # remove build/ e a ISO
```

Fluxo:
1. `ferramentas/gerar_tema.py` gera `build/tema_gerado.h` a partir de `configuracao/identidade.json`.
2. Fontes C/ASM de `kernel/` são compiladas em `build/`.
3. O núcleo é ligado em `0x100000` (`kernel/ligacao.ld`) e convertido para binário plano.
4. `ferramentas/carimbar_cabecalho.py` grava o tamanho no cabeçalho.
5. Estágio 1 e 2 do boot são montados com `nasm`.
6. `xorriso` gera a ISO El Torito.

## Execução

```bash
./scripts/executar.sh
```

- Com ambiente gráfico abre a janela do QEMU; sem janela usa `-display none` e mostra a saída serial.
- No VS Code: **Ctrl+Shift+B**.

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

## Criar um aplicativo

1. Criar `kernel/ui/apps/meu_app.c` implementando `aplicativo_t` (id, nome, descricao, icone, iniciar, desenhar, evento).
2. Declarar em `kernel/ui/apps/apps.h`.
3. Registrar em `kernel/ui/apps/registro.c`.
4. Recompilar.
