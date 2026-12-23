# Interface

A interface gráfica do ChaOS roda no framebuffer VBE (32 bits) com buffer duplo: a cena é desenhada no buffer traseiro e apresentada na tela (inteira ou por região).

## Área de trabalho
- Papel de parede gerado pelo tema (gradiente + brilho suave + estrelas), mantido em cache.
- Ícones de todos os aplicativos registrados, exibidos na área de trabalho (sem botão de Menu).
- Cada ícone abre o aplicativo correspondente.

## Barra de tarefas (topo)
- Fica no **topo** da tela (altura padrão 44 px).
- Mostra o símbolo do ChaOS, atalhos e o relógio no canto superior direito.
- Clicar na data/hora abre o **calendário** (popup).

## Calendário
- Popup aberto pelo relógio da barra (não é aplicativo/janela).
- Aparece abaixo da barra, no canto superior direito.
- Mostra mês/ano, navegação `<`/`>` e grade de dias; o dia da semana acompanha a data selecionada.
- Fecha ao clicar fora ou pressionar `Esc`.

## Janelas
- Barra de título com botões minimizar, maximizar/restaurar e fechar.
- Arraste pela barra de título; foco por clique.
- Conteúdo desenhado por primitivas da UI (painéis, botões, texto, ícones).

## Notificações
- Cartão centralizado, logo abaixo da barra de tarefas.
- Barra de contagem animada; expira automaticamente.

## Cursor
- Cursor de software (seta) desenhado sobre a cena.
- Fundo sob o cursor salvo/restaurado para atualização parcial (sem redesenhar a tela inteira a cada movimento).

## Tema
- Tema padrão: **Floresta** (verdes profundos com destaque verde-menta).
- O tema define as cores da interface (papel de parede, janelas, barra, aplicativos).
- O tema padrão vem de `configuracao/identidade.json` (gerado em build).

## Gráficos e texto
- Primitivas: pixels, retângulos, retângulos arredondados, contornos, linhas, círculos, gradientes, brilho radial, sombras e recorte.
- Fonte bitmap 5x7 própria (célula 8), com acentos do português compostos a partir do glifo base.
- Ícones desenhados por código (primitivas geométricas).
