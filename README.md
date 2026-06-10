# Teste-t-cnico---Desenvolvimento-e-An-lise-de-Incidentes
Teste técnico - Desenvolvimento e Análise de Incidentes

Teste técnico - Desenvolvimento e Análise de Incidentes

Teste técnico - Desenvolvimento e Análise de Incidentes 👨‍💻
Tempo restante

47:59:40

Pergunta 1 de 1
📍Teste Técnico

Objetivo do Desafio:

👉 O teste é composto por duas partes: uma de desenvolvimento e uma de análise.


☝️ Parte 1: Desenvolvimento

Você será responsável por implementar uma funcionalidade ponta a ponta em um módulo do produto.

Sua tarefa envolve a criação/edição de um recurso no front-end, o desenvolvimento da API no back-end, a persistência em banco de dados e a criação de logs mínimos para diagnóstico.



☝️ Parte 2: Análise de Incidente

Você deverá analisar um cenário de incidente (erro recorrente) com base em logs e, a partir disso, sugerir correções e medidas de prevenção.


☝️ Entrega Esperada:

O candidato deverá enviar um link de um repositório no GitHub contendo:

🎯 Instruções claras de execução (README).

🎯 API com seus endpoints documentados.

🎯 Front-end funcional com o fluxo completo e validações.

🎯Testes (unitários e/ou de integração) cobrindo os cenários principais.

🎯Uma breve nota técnica sobre as decisões, trade-offs e possíveis melhorias futuras.


Ah, esperamos que o projeto demonstre suas boas práticas de engenharia e seja autoexplicativo.




Colar link do seu teste aqui 👇

🚀 Estrutura sugerida do projeto
1. Front-end
Framework: React ou Next.js (facilita documentação e testes).

Funcionalidade: CRUD simples (ex.: cadastro/edição de usuários ou tarefas).

Validações: campos obrigatórios, formatos de e-mail, etc.

Comunicação: consumo da API que você vai criar no back-end.

2. Back-end
Framework: Node.js com Express ou NestJS.

Endpoints RESTful documentados (ex.: /api/items).

Middleware para logs básicos (ex.: request/response + erros).

Tratamento de erros com mensagens claras.

3. Banco de Dados
Pode usar PostgreSQL ou MongoDB.

Scripts de migração ou schema inicial.

Persistência completa do recurso criado no front-end.

4. Logs
Logar requisições (método, rota, status).

Logar erros recorrentes com stack trace.

Sugestão: usar winston ou pino.

5. Testes
Unitários: funções isoladas (ex.: validação de dados).

Integração: endpoints da API (ex.: usando supertest).

Cobrir cenários principais: sucesso, erro de validação, erro de servidor.

6. README
Instruções de execução (instalação, dependências, como rodar front/back).

Como rodar os testes.

Documentação dos endpoints (pode usar Swagger ou Postman Collection).

Nota técnica: explicar decisões (ex.: escolha de framework), trade-offs e melhorias futuras.

🛠️ Parte 2: Análise de Incidente
Exemplo de como você pode estruturar:

Cenário: Erro recorrente de timeout em chamadas à API.

Logs: mostram que requisições demoram >30s em consultas pesadas.

Causa provável: falta de índice no banco de dados ou queries mal otimizadas.

Correções:

Criar índices nos campos mais consultados.

Revisar queries e usar paginação.

Implementar retry com backoff exponencial no front-end.

Prevenção:

Monitoramento com alertas (Prometheus/Grafana).

Testes de carga periódicos.

Revisão de código focada em performance.

👉 Minha sugestão é você criar um repositório no GitHub com essa estrutura mínima e colocar o link aqui.
Se quiser, eu posso te ajudar a montar um esqueleto inicial do projeto (front + back + README básico) para acelerar sua entrega. 
