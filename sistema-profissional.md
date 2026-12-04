# Sistema Profissional — Rascunho de Descoberta

> Documento inicial. Todas as decisões abaixo são hipóteses a validar com casos reais.

## 1. Objetivo

Criar uma forma padronizada de captar, diagnosticar, executar, documentar e acompanhar serviços de:

- desenvolvimento front-end;
- suporte técnico e infraestrutura;
- organização e gestão de TI;
- atendimento recorrente.

O sistema deve reduzir trabalho repetitivo, melhorar a qualidade das entregas e preservar a decisão humana em ações críticas.

## 2. Metodologia-base: C.D.E.A.

### Captar

- Registrar cliente, origem do contato e necessidade inicial.
- Classificar a demanda: front-end, suporte avulso, projeto de TI ou contrato recorrente.
- Definir urgência e impacto.

### Diagnosticar

- Fazer perguntas específicas por tipo de serviço.
- Levantar ambiente, sintomas, restrições, riscos e resultado esperado.
- Separar fato observado de hipótese.
- Definir escopo, critérios de aceite e itens fora do escopo.

### Executar

- Criar checklist antes de alterar qualquer ambiente.
- Registrar estado inicial e manter plano de reversão.
- Executar e testar.
- Coletar evidências da solução ou entrega.

### Acompanhar

- Entregar resumo em linguagem simples.
- Registrar solução, acessos tratados e recomendações.
- Confirmar aceite do cliente.
- Agendar retorno e identificar oportunidade de prevenção ou recorrência.

## 3. Fluxo comum dos serviços

```text
Contato -> Triagem -> Diagnóstico -> Proposta -> Aprovação
        -> Execução -> Validação -> Entrega -> Pós-atendimento
```

Cada etapa deve possuir:

- responsável;
- entrada mínima;
- checklist;
- saída esperada;
- status;
- próximo passo.

## 4. Agentes de IA — primeira arquitetura

### Agente de Triagem

Transforma mensagens soltas em uma ficha de atendimento, identifica informações ausentes e sugere prioridade. Não promete prazo nem preço.

### Agente de Diagnóstico

Monta perguntas e hipóteses conforme o serviço. Produz um plano de verificação, mas não executa mudanças automaticamente.

### Agente de Propostas

Converte o diagnóstico aprovado em escopo, entregáveis, exclusões, prazo estimado e texto de proposta. Valores continuam sujeitos à sua aprovação.

### Agente de Execução

Gera checklists, comandos sugeridos, plano de testes e plano de reversão. A execução em máquinas, contas ou produção exige autorização humana.

### Agente de Documentação

Organiza notas, evidências, solução aplicada e instruções para o cliente. Também alimenta uma base de conhecimento reutilizável.

### Agente de Relacionamento

Prepara mensagens de acompanhamento, lembretes de manutenção e oportunidades de plano recorrente. Nenhuma mensagem é enviada sem revisão no estágio inicial.

## 5. Automações candidatas

### Prioridade alta e baixo risco

- formulário ou modelo único de entrada;
- criação automática da pasta/ficha do atendimento;
- classificação do tipo de serviço;
- geração de perguntas de diagnóstico;
- geração de proposta a partir de modelo;
- checklist específico por serviço;
- resumo de atendimento e relatório de entrega;
- lembrete de retorno ao cliente.

### Para uma fase posterior

- integração com WhatsApp, e-mail ou agenda;
- inventário automatizado de computadores e redes;
- monitoramento e alertas;
- cobrança e renovação de planos;
- execução remota assistida;
- painel de métricas comerciais e operacionais.

## 6. Regras de segurança e qualidade

- IA não inventa diagnóstico, evidência, preço ou prazo.
- Senhas e dados sensíveis não entram em prompts ou documentos comuns.
- Alterações destrutivas, acessos, compras, envios e publicação exigem aprovação.
- Toda intervenção técnica deve ter backup ou plano de reversão quando aplicável.
- O cliente deve entender escopo, riscos e critérios de aceite.
- Decisões importantes ficam registradas.

## 7. Informações que ainda precisamos descobrir

- Quais serviços são realizados hoje, na prática.
- Quais serviços têm maior demanda, margem e satisfação.
- Como os clientes chegam e como o atendimento acontece.
- Quais etapas mais consomem tempo ou geram retrabalho.
- Quais ferramentas e canais já são usados.
- O que pode ser automatizado sem comprometer confiança e segurança.
- Quais serviços podem virar pacotes ou planos recorrentes.

## 8. Próximo experimento

Usar os três atendimentos mais recentes como amostra. Para cada um, registrar:

1. pedido original do cliente;
2. perguntas feitas;
3. diagnóstico;
4. solução aplicada;
5. tempo gasto;
6. preço cobrado;
7. dificuldades e retrabalho;
8. mensagem ou documento entregue;
9. possibilidade de recorrência.

Com esses casos, a metodologia será ajustada antes de escolher ferramentas ou construir automações.

## 9. Critérios para o primeiro MVP

O primeiro MVP deve conseguir:

- receber uma demanda em texto livre;
- gerar uma ficha estruturada;
- indicar perguntas faltantes;
- produzir um checklist de diagnóstico;
- preparar uma proposta revisável;
- gerar o relatório final;
- manter histórico pesquisável.

Não fará, inicialmente, envio automático, cobrança, acesso remoto ou alterações em ambientes de clientes.
