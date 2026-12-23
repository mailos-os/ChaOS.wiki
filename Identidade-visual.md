# Identidade visual

A identidade visual do ChaOS é original. O tema padrão é **Aurora**.

## Princípios

- Fundo escuro profundo, texto claro e destaque azul-violeta.
- Cantos arredondados, sombras suaves.
- Hierarquia por espaço e tipografia.
- Movimento discreto (cursor próprio, notificações com barra de vida, relógio).
- Português em toda a interface.

## Elementos

- **Símbolo:** anel com abertura e ponto orbital (usado no botão/menu/sobre).
- **Fonte:** bitmap 5x7 desenhada no código (célula 8), com acentos do português compostos a partir do glifo base.
- **Ícones:** desenhados por primitivas geométricas.
- **Cursor:** seta 12x18 com contorno escuro e preenchimento branco.

## Cores do tema Aurora

| Token | Uso | Valor |
|-------|-----|-------|
| `fundo` | fundo geral | `#070B18` |
| `fundo_secundario` | conteúdo de janelas | `#0E1530` |
| `superficie` | janelas | `#121A33` |
| `superficie_alta` | barras e painéis | `#1A2444` |
| `borda` | contornos | `#2A3761` |
| `texto` | texto principal | `#E8ECFF` |
| `texto_suave` | texto secundário | `#93A0C8` |
| `destaque` | foco e ações | `#6C8CFF` |
| `destaque_secundario` | aurora/detalhes | `#C46CFF` |
| `sucesso` | confirmações | `#4ADE80` |
| `aviso` | atenção | `#FBBF24` |
| `perigo` | fechar/erros | `#F87171` |

## Temas

| Tema | Caráter |
|------|---------|
| **Aurora** (padrão) | noite profunda com azul e violeta |
| **Claro** | superfícies claras, texto escuro |
| **Floresta** | verdes profundos com destaque verde-menta |

## Personalização

Os valores do tema padrão vêm de `configuracao/identidade.json`. `ferramentas/gerar_tema.py` converte o JSON em `build/tema_gerado.h` durante a compilação. Temas adicionais ficam em `kernel/ui/tema.c`.
