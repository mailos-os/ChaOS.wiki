# Aplicativos

Os aplicativos ficam em `usuario/ui/apps/` e são registrados em `usuario/ui/apps/registro.c`. Cada um implementa a interface `aplicativo_t` (iniciar, desenhar, evento, encerrar).

Cada aplicativo também é gerado como um **executável standalone separado** (extensão `.mai`) na pasta `aplicativos/` da ISO:

- `aplicativos/arquivos.mai`
- `aplicativos/configuracoes.mai`
- `aplicativos/notas.mai`
- `aplicativos/monitor.mai`

Os launchers standalone ficam em `usuario/launchers/`. A interface principal (`chaos-interface.mailos`) continua integrando os apps no ambiente gráfico.

## Arquivos
Explorador do sistema de arquivos (MAFS).

- Mostra os arquivos reais da ISO (`chaos-arranque.mailos`, `boot.catalog`, `chaos-nucleo.mailos`, `chaos-interface.mailos`), a pasta `/bibliotecas` (bibliotecas do sistema `.bib`) e a pasta `/usuario`.
- Navegação por duplo clique em pastas/arquivos; clicar na barra de caminho sobe um nível.
- Botão **Voltar** (não aparece na raiz).
- A partir de `/usuario`: **Nova pasta**; com um item selecionado: **Renomear**, **Mover**, **Excluir**.
- Em `/usuario/notas`: botão **Criar nota**.
- A pasta `notas` é protegida (não pode ser renomeada, movida ou excluída).
- **Mover**: abre um seletor de destino (inicia em `/usuario`), não permite subir acima de `/usuario` e oculta o item sendo movido (e a pasta `notas`) da lista.
- Modo de seleção para salvar (usado pelo Notas): inicia em `/usuario/notas`, permite voltar até `/usuario` e só permite salvar dentro de `/usuario`.

## Notas
Editor de texto simples.

- Abre uma nota nova **sem caminho** (sem nome).
- **Salvar** (botão ou `Ctrl+S`): se a nota já tem caminho, salva; se não tem, abre o seletor de arquivos em `/usuario/notas` para escolher onde salvar (o arquivo é criado na pasta escolhida).

## Configurações
Ajustes do sistema (abas **Tela**, **Mouse** e **Sistema**).

- **Tela**: brilho da tela.
- **Mouse**: sensibilidade (1x a 4x, padrão 3x).
- **Sistema**: botões **Reiniciar** e **Desligar** e informações (Codinome, Versão/Compilação, Arquitetura x86_64, Sistema de arquivos em RAM, Memória utilizada).

## Monitor do Sistema
Exibe o estado do sistema (atualiza automaticamente a cada ~1 s enquanto está em foco).

- **RAM**: memória física em uso/livre e tabelas de página.
- **Sistema**: tempo ligado, alocador do núcleo, temporizador.
- **Processos**: lista de processos, janelas e tarefa em foco.
