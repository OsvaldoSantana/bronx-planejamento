# Arquitetura — Bronx Planejamento

[← Voltar ao README](../README.md) · [Glossário](GLOSSARIO.md)

## 1. Organização real

Os dois HTML são aplicações autônomas, com CSS e JavaScript embutidos. Não existe uma pasta `src`, serviço backend próprio ou manifesto npm. A navegação troca visões dentro da página.

[index.html](../index.html) é a entrada padrão e contém mais visões que [programacao_bronx.html](../programacao_bronx.html). Ambos foram preservados; decidir qual será mantido é uma decisão pendente.

## 2. Estado e armazenamento

```mermaid
flowchart TD
  U["Ação na interface"] --> S["Objeto state"]
  S --> B{"Firebase inicializado?"}
  B -->|Sim| R["Gravar estado no nó remoto"]
  B -->|Não| L["window.storage ou localStorage"]
  R --> E["Evento value atualiza estado"]
  E --> V["Renderizar visões"]
  L --> V
```

| Elemento | `index.html` | `programacao_bronx.html` |
|---|---|---|
| Chave local | `bronx-prog-v5` | `bronx-prog-v4` |
| Nó Firebase | `bronx_planejamento` | `bronx_planejamento` |
| Persistência remota | `fbRef.set(state)` | `fbRef.set(state)` |
| Configuração | Objeto `FIREBASE_CONFIG` embutido | Objeto `FIREBASE_CONFIG` embutido |

`startBackend` observa o nó remoto. Se ele não tiver conteúdo, a rotina inicializa os dados e chama `save`. `lastWritten` evita reprocessar uma cópia idêntica recém-escrita; isso não é controle de concorrência entre pessoas.

Uma falha de gravação remota é tratada no console. O ramo remoto de `save` não demonstra uma fila persistente de sincronização ou um backup local automático equivalente. Não prometa recuperação de todas as edições apenas por existir `localStorage`.

## 3. Relação entre cadastros e operação

| Conjunto | Função |
|---|---|
| `workers` | Pessoas que podem ser alocadas |
| `obras` | Obras e seus atributos |
| `services` | Serviços e produtividade de referência |
| `allocations` | Vínculo de pessoa, dia, obra, serviço e local |
| `metas` | Quantidade, prazo e avanço por frente/meta |
| `producoes` | Registros consultados no acompanhamento |

As referências usam identificadores. Alterações em cadastros precisam considerar alocações e metas já existentes.

## 4. Fórmulas observadas em index.html

| Indicador | Regra do código | Interpretação |
|---|---|---|
| Dias de planejamento | `networkdays(inicio, fim)` conta segunda a sexta | Não há calendário de feriados nessa função |
| Ritmo necessário | Quantidade da meta ÷ dias úteis | Quantidade por dia para cumprir o prazo |
| Efetivo necessário | Arredondamento para cima de ritmo ÷ produtividade | Pessoas estimadas pela premissa cadastrada |
| HD realizado | Quantidade de alocações com pessoa e `realizado` | Conta registros realizados, não horas medidas |
| Produtividade apurada | Quantidade executada ÷ HD correspondente | Depende da consistência das alocações e do avanço |
| Físico da obra | Soma do executado ÷ soma das quantidades | Ponderação por quantidade |
| Valor previsto | Quantidade da meta × preço informado | Estimativa derivada do cadastro |
| Valor medido na tela | Quantidade executada × preço informado | Não comprova faturamento ou recebimento no ERP |

Exemplo **fictício**: uma meta de 100 m² em cinco dias úteis, com produtividade de 10 m²/HD, gera ritmo de 20 m²/dia e efetivo calculado de duas pessoas. A aplicação não valida automaticamente se a produtividade se aplica ao serviço real.

Há indicadores semanais e de obra com agregações diferentes. `obraPdoWeek` faz média dos percentuais das metas consideradas; `obraControl` usa quantidades agregadas. Não compare os dois números como se fossem a mesma métrica.

## 5. Decisões observadas

| Escolha atual | Benefício | Limite |
|---|---|---|
| Arquivo HTML único | Distribuição simples | Interface, cálculos e armazenamento acoplados |
| Persistência do estado inteiro | Implementação direta | Edições simultâneas podem disputar a mesma estrutura |
| Produtividade editável | Permite adaptar premissas | Exige origem e calibração dos coeficientes |
| Duas versões no mesmo repositório | Preserva alternativas existentes | Compartilham nó remoto, mas não o mesmo conjunto de recursos |
| Exportação na interface | Permite consultar recortes | Não há política de backup/restauração completa documentada |

## 6. Roteiro para alterar com clareza

Uma mudança de cálculo deve informar a fórmula anterior, a proposta e um exemplo numérico fictício. Uma mudança de persistência deve explicar como preserva os dados existentes e evita interferência entre versões. Uma mudança visual deve mostrar qual decisão fica mais fácil de tomar.

Antes de operar sobre a base real, confirme configuração, regras de acesso e versão em uso. As definições futuras ficam no [planejamento](../README.md#planejamento).

