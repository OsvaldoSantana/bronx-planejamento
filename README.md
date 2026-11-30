# 📅 Bronx Planejamento — equipes, metas e execução

![HTML e JavaScript](https://img.shields.io/badge/linguagens-HTML_%2B_JavaScript-e34f26?labelColor=30363d)
![Firebase](https://img.shields.io/badge/persist%C3%AAncia-Firebase_%2F_local-ffca28?labelColor=30363d)
![Manutenção a definir](https://img.shields.io/badge/manuten%C3%A7%C3%A3o-a_definir-facc15?labelColor=30363d)

**Conecte a programação semanal das pessoas às metas e ao acompanhamento das obras.** A interface organiza alocações, prazos, quantidades e indicadores para ajudar a comparar o planejado com o registrado na execução.

| Público | Uso principal | Estado |
|---|---|---|
| Planejamento e coordenação de equipes de obra | Distribuir recursos, definir metas e acompanhar execução | 🟢 Implementação disponível; 🟡 versão canônica, manutenção e próximos marcos a definir |

**Guia de leitura:** [Começar](#-começar) · [Percurso de operação](#-percurso-de-operação) · [Como funciona](#-como-funciona) · [Planejamento](#planejamento) · [Glossário](docs/GLOSSARIO.md)

> **Legenda:** 🟢 Implementado/evidenciado · 🔵 Em andamento documentado · 🟡 Pendente/a definir · 🟣 Experimental · 🔴 Bloqueio/cuidado concreto. Cor e símbolo sempre vêm acompanhados de texto; “implementado” não significa homologado.

## 🎯 Propósito e direção

O projeto relaciona **quem trabalha**, **em qual obra/serviço**, **em que dia** e **para qual meta**. O código permite comparar demanda de equipe, alocação e avanço registrado.

A visão de produto além dessas capacidades, a continuidade e os marcos de evolução estão **a definir**. Dois HTML convivem no repositório e não são equivalentes:

| Arquivo | Característica observada | Orientação de leitura |
|---|---|---|
| [index.html](index.html) | Programação, conferência, mapa de recursos, fechamento, quadro QGD, metas, Gantt, evolução e controle | Entrada padrão de um servidor estático e versão com mais recursos |
| [programacao_bronx.html](programacao_bronx.html) | Programação, conferência, diário, metas, evolução e cadastros | Variante com conjunto menor de telas; destino ainda a definir |

Nenhum arquivo foi declarado oficialmente descontinuado. A escolha da versão mantida precisa ser registrada.

## 🚀 Começar

### Escolher o ambiente antes de abrir

> [!WARNING]
> Os dois HTML têm configuração Firebase e usam o mesmo nó remoto. A inicialização pode carregar dados e, se o nó estiver vazio, gerar e salvar os registros iniciais. Abrir uma cópia local não garante isolamento.

Para estudar sem acessar a base remota:

1. Faça uma cópia de `index.html` em uma pasta de estudo fora do repositório.
2. Nessa cópia, substitua o objeto atribuído a `FIREBASE_CONFIG` por `null`:
   ```javascript
   const FIREBASE_CONFIG = null;
   ```
3. Abra um terminal na pasta da cópia e sirva os arquivos por HTTP:
   ```bash
   python -m http.server 8000 --bind 127.0.0.1
   ```
4. Acesse [localhost:8000](http://localhost:8000). Se necessário, use `python3` no lugar de `python`.

Você precisa de navegador, Python 3 para esse servidor simples e internet para carregar bibliotecas CDN. Não há build npm. O modo local guarda dados no navegador; isso não transforma a aplicação em uma solução inteiramente offline.

Para operação conectada, o responsável deve confirmar o projeto Firebase, o nó de dados e as regras de acesso antes de disponibilizar a interface à equipe.

## 🧭 Percurso de operação

| Pergunta | Tela / ação | Resultado |
|---|---|---|
| Quem e o que posso planejar? | **Cadastros** | Funcionários, obras, serviços e produtividade de referência |
| Qual resultado preciso alcançar? | **Metas (PDO)** | Quantidade, serviço, prazo e valores informados |
| Onde alocar cada pessoa? | **Programação** | Distribuição por dia, obra, serviço e local |
| A equipe atende à demanda? | **Conferência** e **Mapa de Recursos** | Comparação entre necessidade calculada e alocações |
| O que ocorreu? | **Fechamento** e atualização de metas | Registros usados no avanço e produtividade |
| Onde há desvio? | **Quadro (QGD)**, **Gantt PDO**, **Evolução** e **Controle** | Visões de prazo, físico e valores calculados |
| Como consultar fora da tela? | Exportar CSV, JSON ou imprimir | Recortes gerados pela interface |

> [!TIP]
> Comece por uma obra e uma meta fictícias no modo local. Entenda como quantidade, prazo e produtividade alteram a necessidade de pessoas antes de interpretar os totais da carteira.

As siglas e unidades estão no [glossário](docs/GLOSSARIO.md). Os coeficientes iniciais são valores do código; sua adequação à operação precisa de calibração.

## 🧩 Como funciona

```mermaid
flowchart TD
  C["Cadastros e produtividade"] --> M["Metas por obra e serviço"]
  M --> D["Demanda de equipe"]
  P["Programação das pessoas"] --> A["Comparação e acompanhamento"]
  D --> A
  E["Execução registrada"] --> A
  A --> V["Quadro, Gantt e controle"]
```

| Camada | Onde localizar | Responsabilidade |
|---|---|---|
| Interface | `renderProg`, `renderMetas`, `renderGantt`, `renderCtrl` | Apresentação das visões |
| Cálculos | `metaCalc`, `prodApurada`, `obraControl` | Efetivo, produtividade e indicadores |
| Estado | Objeto `state` | Cadastros, alocações, metas e registros |
| Persistência | `startBackend`, `load`, `save` | Firebase ou armazenamento local |
| Referência técnica | [docs/ARQUITETURA.md](docs/ARQUITETURA.md) | Fórmulas, limites e decisões observadas |

A função `save` grava o estado inteiro no nó Firebase quando conectado. O modo local usa `window.storage`, quando disponível, ou `localStorage`. A arquitetura atual não demonstra controle de conflitos de edição simultânea.

<a id="planejamento"></a>

## 🗺️ Planejamento
| Estado | Capacidade ou decisão | Evidência / próximo esclarecimento |
|---|---|---|
| 🟢 Implementado | Programação, metas e cadastros | Funções de renderização em ambos os HTML |
| 🟢 Implementado em `index.html` | Recursos, Gantt e controle | `renderMapa`, `renderGantt`, `renderCtrl` |
| 🟢 Implementado | Exportações e impressão | Comandos disponíveis na interface |
| 🔴 Cuidado concreto | Duas versões escrevem no mesmo nó remoto | Definir uso de cada versão e evitar misturar contratos |
| 🟡 A definir | Versão canônica e destino da variante | Decisão do mantenedor, preservando histórico |
| 🟡 A definir | Calibração de produtividade e regras de acesso | Confirmar premissas e ambiente autorizado |
| 🟡 A definir | Manutenção, prioridades e licença | Sem cronograma aprovado no repositório |

## 🤝 Contribuição e licença

Use [CONTRIBUTING.md](CONTRIBUTING.md) para mudanças. Relatos devem indicar a versão HTML, o modo local/remoto e um exemplo fictício de meta e alocação.

**Licença a definir.** Não há `LICENSE` versionado. A licença do código, da marca e dos dados de cadastro precisa ser decidida pelo titular dos direitos.

