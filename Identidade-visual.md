# Identidade visual

A identidade visual do ChaOS é original. O tema padrão é **Floresta**.

## Princípios

- Fundo verde profundo, texto claro e destaque em verde-menta.
- Cantos arredondados, sombras suaves.
- Hierarquia por espaço e tipografia.
- Movimento discreto (cursor próprio, notificações com barra de vida, relógio).
- Português em toda a interface.

## Elementos

- **Símbolo:** anel com abertura e ponto orbital (usado no botão/menu/sobre).
- **Fonte:** bitmap 5x7 desenhada no código (célula 8), com acentos do português compostos a partir do glifo base.
- **Ícones:** desenhados por primitivas geométricas.
- **Cursor:** seta 12x18 com contorno escuro e preenchimento branco.

## Cores do tema Floresta

| Token | Uso | Valor |
|-------|-----|-------|
| `fundo` | fundo geral | `#061410` |
| `fundo_secundario` | conteúdo de janelas | `#0A201A` |
| `superficie` | janelas | `#0E2820` |
| `superficie_alta` | barras e painéis | `#14342A` |
| `borda` | contornos | `#264E3E` |
| `texto` | texto principal | `#E6FAF0` |
| `texto_suave` | texto secundário | `#8CB4A0` |
| `destaque` | foco e ações | `#50DCA0` |
| `destaque_secundario` | detalhes/realces | `#E6DC64` |
| `sucesso` | confirmações | `#5AE68C` |
| `aviso` | atenção | `#F0C85A` |
| `perigo` | fechar/erros | `#F06E6E` |

## Tema

| Tema | Caráter |
|------|---------|
| **Floresta** (padrão) | verdes profundos com destaque verde-menta |

## Personalização

Os valores do tema padrão vêm de `configuracao/identidade.json`. `ferramentas/gerar_tema.py` converte o JSON em `build/tema_gerado.h` durante a compilação. O tema fica definido em `usuario/ui/tema.c`.
