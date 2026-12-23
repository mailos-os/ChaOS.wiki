# Sistema de arquivos

O ChaOS usa o **MAFS** (Mailos File System), um sistema de arquivos próprio, acessado por caminhos através do VFS.

## Visão geral

- Volume de **1 MiB em RAM** (alocado na inicialização; sem driver de disco).
- Montado em `vfs_iniciar()` (`kernel/sistema_arquivos/vfs.c`): o buffer é alocado, formatado e populado com a estrutura inicial.
- Acesso por caminhos no VFS (ex.: `/usuario/notas/nota-1.txt`).

## Estrutura no disco (MAFS)

| Bloco | Conteúdo |
|-------|----------|
| 0 | superbloco |
| 1 | bitmap de blocos |
| 2 | bitmap de inodes |
| 3..N | tabela de inodes |
| N+1.. | dados |

- Blocos de 1 KiB; inode de 64 bytes (tipo, tamanho, 10 blocos diretos, 1 bloco indireto simples, datas).
- Diretórios são arquivos com entradas de 32 bytes (`inode` + nome).
- Inode raiz = 1.

## Conteúdo inicial

Ao iniciar, o VFS cria:
- `/usuario`
- `/usuario/notas`
- `/aplicativos`
- `/aplicativos/arquivos.mai` (executável standalone do app Arquivos)
- `/aplicativos/configuracoes.mai` (executável standalone do app Configurações)
- `/aplicativos/notas.mai` (executável standalone do app Notas)
- `/aplicativos/monitor.mai` (executável standalone do app Monitor do Sistema)
- `/chaos-arranque.mailos` (texto informativo do arranque)
- `/boot.catalog` (texto informativo do catálogo El Torito)
- `/chaos-nucleo.mailos` (texto informativo do núcleo)
- `/chaos-interface.mailos` (texto informativo do espaço do usuário/interface)

## Operações (VFS/MAFS)

- Criar diretório e criar arquivo
- Ler e escrever arquivo
- Listar diretório
- Verificar existência
- Remover
- Mover
- Renomear
