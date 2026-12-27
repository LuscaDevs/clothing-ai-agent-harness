# TECH-002 — Agent Context & Token Optimization

## Status

Proposta operacional para reduzir contexto redundante e chamadas desnecessárias no Antigravity sem comprometer qualidade, segurança ou governança.

**Escopo desta entrega:** documentação e protocolo operacional. Não altera agentes, Rules, Skills, manifests ou código dos repositórios de produto.

## 1. Princípios

1. **Medir antes de otimizar:** tamanho de arquivo, quantidade de Skills e tokens de customização não comprovam, isoladamente, o contexto efetivamente enviado ao modelo.
2. **Progressive disclosure verificável:** diretórios separados e descrições curtas não garantem lazy loading. Validar o comportamento na versão instalada do Antigravity.
3. **Menor contexto suficiente:** carregar apenas instruções, fontes e histórico necessários à tarefa atual.
4. **Prefixo estável:** manter instruções globais invariáveis e evitar reescrevê-las a cada etapa; colocar detalhes variáveis da tarefa depois do contexto estável quando a plataforma permitir.
5. **Qualidade como restrição:** nunca remover aprovação humana, revisão independente, testes, segurança ou evidências para reduzir tokens.
6. **Não duplicar descoberta:** reutilizar achados verificados e reabrir fontes apenas quando mudaram ou forem decisivas para a conclusão.

## 2. Política de início de sessão

Antes de iniciar uma tarefa:

- Classificar a tarefa como pergunta simples, mudança pontual, feature, arquitetura, QA ou trabalho cross-repo.
- Selecionar um agente principal. Não delegar perguntas, explicações ou tarefas que possam ser concluídas com segurança pelo agente atual.
- Identificar somente as Skills relevantes ao domínio e à atividade.
- Consultar documentos de referência por tópico/trecho; evitar leitura integral de ADRs, propostas e históricos sem necessidade.
- Reutilizar o estado validado fornecido pelo usuário ou por um handoff recente, confirmando apenas fatos que possam ter mudado.
- Registrar o modelo, workspace e configuração usados quando a tarefa fizer parte de um benchmark.

## 3. Gestão do ciclo de vida da sessão

### 3.1 Marcos de compactação

Compactar ou transferir o trabalho em marcos naturais, em vez de esperar a sessão acumular dezenas de etapas:

- após concluir uma fase independente (descoberta, proposta, implementação ou QA);
- antes de iniciar uma investigação não relacionada;
- antes de uma pausa longa, se o contexto estiver grande;
- quando a interface indicar que uma parcela substancial da janela de contexto está ocupada.

Como ponto de partida operacional, revisar a sessão ao atingir aproximadamente 60–70% da janela disponível e preferir uma nova sessão antes de ultrapassar 80% quando houver uma fronteira de trabalho clara. Esses percentuais são heurísticas iniciais, não limites oficiais nem garantia de economia; ajustar com medições na versão/modelo em uso.

Não executar compactação automaticamente se isso puder descartar evidências, decisões ou instruções de aprovação. Primeiro produzir um handoff verificável.

### 3.2 Handoff entre sessões

O handoff deve conter somente:

- **Objetivo e escopo:** o que está sendo realizado e o que está fora do escopo.
- **Estado:** fase atual e resultado já alcançado.
- **Decisões:** decisões aprovadas, restrições e questões em aberto.
- **Evidências:** caminhos/links e linhas relevantes; não copiar arquivos inteiros.
- **Alterações:** arquivos modificados e estado do diff/branch, quando aplicável.
- **Validação:** comandos executados e resultados exatos; separar mocks de integrações reais.
- **Próxima ação:** uma ação objetiva e seus critérios de conclusão.
- **Gate:** aprovação explícita necessária antes de qualquer etapa restrita.

Não incluir transcrições completas, logs extensos ou conteúdo integral de documentos quando referências e resumos forem suficientes.

### 3.3 Template de handoff

```markdown
## Handoff — [tarefa]

- Objetivo:
- Escopo / fora do escopo:
- Fase e estado atual:
- Decisões aprovadas / restrições:
- Evidências (paths, links e linhas):
- Arquivos alterados / branch:
- Validações executadas (comandos e resultados):
- Pendências / riscos:
- Próxima ação:
- Aprovação necessária:
```

### 3.4 Continuidade de modelo e sessão

Quando a seleção de modelo estiver sob controle do usuário, manter o mesmo modelo durante a conversa. A telemetria apresentada no diagnóstico mostrou cache misses após alternâncias Neon/Hydrogen; isso justifica uma política operacional conservadora, mas não prova por si só o mecanismo interno do cache.

- Não alternar modelo dentro de uma conversa já acima de aproximadamente 30K tokens de contexto acumulado.
- Se planejamento e implementação exigirem modelos diferentes, concluir o planejamento com um handoff compacto e iniciar uma nova sessão para implementação.
- Usar marcos naturais e, como alerta operacional, revisar a necessidade de handoff ao redor de 100K–150K tokens de contexto ativo.
- Esses valores são heurísticas derivadas do perfil observado, não limites oficiais do Antigravity, do modelo ou do provedor.
- O harness não consegue impor troca de sessão, TTL, cache KV ou compactação automática; a regra orienta o fluxo humano/agente.

## 4. Política de delegação e subagentes

- Delegar somente quando houver especialização necessária, revisão independente ou tarefas realmente independentes.
- Não solicitar a dois agentes a mesma descoberta ou análise.
- Paralelizar apenas entregas sem dependência entre si e sem edição concorrente dos mesmos arquivos.
- Como padrão, usar no máximo dois subagentes simultâneos. Exceções exigem justificativa explícita de independência, saída esperada e custo/benefício.
- Fornecer handoff compacto com objetivo, critérios de aceite, achados verificados, restrições, saída solicitada e verificações.
- O QA de release permanece independente e read-only; não remover essa etapa para economizar contexto.

## 5. Leitura e retorno de ferramentas

- Preferir busca por símbolo, termo ou heading e leitura de intervalos específicos.
- Não reler arquivos já verificados no mesmo estado do repositório, salvo mudança, dúvida ou criticidade.
- Limitar resultados de busca e comandos a arquivos/linhas relevantes.
- Para logs e saídas extensas, extrair erros, resumo, contagens e trechos relevantes; preservar o caminho para a fonte completa.
- Não despejar arquivos binários, imagens em base64, lockfiles ou diretórios inteiros no contexto.
- Ao concluir uma etapa, reportar somente mudanças, decisões e evidências novas.

## 6. Cache e estabilidade de contexto

O harness não controla diretamente a implementação de prompt caching do Antigravity ou do provedor. Portanto, estas práticas são hipóteses operacionais a validar, não garantias:

- manter Rules globais pequenas, estáveis e sem conteúdo específico de uma tarefa;
- evitar alterações cosméticas/reordenação frequente de instruções globais;
- evitar duplicar a mesma regra em core, agente, Skill e documentação local;
- manter conteúdo variável da tarefa em handoffs/contexto específico;
- registrar cache hit/miss por step quando o monitor disponibilizar essa informação;
- correlacionar misses com mudanças observáveis no prompt/contexto, pausa, modelo e sessão, sem presumir causalidade.

Um cache miss isolado não justifica reescrever o harness. Investigar recorrência e evidência por sessão/step.

## 7. Validação do carregamento no Antigravity

Para cada configuração suportada (backend isolado, frontend isolado e multi-folder):

1. Registrar versão exata do Antigravity, workspace e modelo.
2. Capturar Settings → Projects → Customizations: agentes, Rules, Skills e tokens exibidos.
3. Inspecionar `/agents`, `/skills` e `/context` na CLI somente quando disponíveis na versão instalada.
4. Executar prompts controlados que acionem uma Skill de backend e uma de frontend.
5. Verificar se o corpo de Skills não relacionadas está efetivamente ausente do contexto, quando a plataforma expuser essa informação.
6. Repetir após atualização do Antigravity; não extrapolar comportamento de uma versão para outra.

**Regra documental:** descrever como lazy-loaded somente o que foi observado e registrado na versão testada. Caso contrário, usar “organizado para carregamento progressivo; comportamento runtime não comprovado”.

## 8. Benchmark antes/depois

Usar o playbook em `docs/validation-playbook.md`. Comparar tarefas equivalentes, mesmo modelo, versão, workspace, prompt, estado de código e critérios de aceite.

Registrar separadamente:

- tokens de customização, se exibidos;
- tokens de entrada/saída ou consumo da cota, se disponíveis;
- cache hit/miss e tokens cacheados/não cacheados;
- número de steps, chamadas de ferramenta e invocações de agentes;
- subagentes e finalidade;
- leituras repetidas e volume de saída de ferramentas;
- duração, retries e resultado dos critérios de aceite;
- findings de QA e defeitos escapados.

Executar pelo menos três repetições por cenário variável e comparar medianas. Não converter custo equivalente estimado em consumo real de cota. Não alegar economia percentual sem baseline comparável.

### Cenários mínimos

1. Pergunta simples sem delegação.
2. Alteração pequena e localizada.
3. Tarefa backend com CAG/Gemini.
4. Tarefa frontend com UI.
5. Mudança de contrato cross-repo.
6. Revisão independente de diff.

### Critério de aceitação

Aceitar uma otimização somente quando reduzir tokens/contexto ou trabalho redundante sem regressão material em:

- correção e critérios de aceite;
- testes, build e validação;
- segurança e privacidade;
- integridade do catálogo e fidelidade de vestuário;
- detecção de problemas pelo QA;
- gates de aprovação e rastreabilidade.

## 9. Plano incremental

| Fase | Entrega | Condição para avançar |
|---|---|---|
| 1. Runtime baseline | Medição real das customizações e do contexto carregado | Evidência registrada por workspace |
| 2. Context hygiene | Remover duplicações comprovadas e ajustar descrições/escopo | Diff revisado e regressão comportamental aprovada |
| 3. Session lifecycle | Adotar handoff e marcos de compactação | Handoffs preservam decisões e evidências |
| 4. Orchestration | Ajustar delegação com base em dados de uso | Menos trabalho duplicado sem perda de QA |
| 5. Benchmark | Comparativo antes/depois | Melhoria mensurável sem regressão de qualidade |

## 10. Limitações e não objetivos

- O harness não pode impor limites de janela, TTL de cache ou seleção de pool/modelo se o Antigravity não expuser essas configurações.
- O harness não deve prometer que `/compact`, diretórios de Skills ou manifests produzem determinado comportamento sem teste na versão instalada.
- Não alterar código de backend/frontend como parte desta iniciativa.
- Não remover regras de governança, segurança, aprovação ou QA.
- Não assumir que redução do tamanho dos arquivos equivale à mesma redução no consumo total da cota.
