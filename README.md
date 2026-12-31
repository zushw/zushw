# Murilo Chiquetti Galina

Engenheiro de software back-end em São Paulo. Python, Node.js, Java e Go, com foco em mensageria, microsserviços e IA aplicada.

## Experiência

- **Plataforma de logística (atual):** migração de monolito para microsserviços, com definição das fronteiras de domínio e dos contratos. Primeiro serviço extraído: gateway de SMS em FastAPI e Celery, integrado por RabbitMQ, SQS e SNS, com idempotência, consentimento e janela de envio. Motor de quilometragem a partir de GPS com filas BullMQ. NestJS, PostgreSQL, Redis, AWS, Terraform.
- **IA financeira sobre ERP:** co-liderança de um sistema multiagente em FastAPI e PostgreSQL. Cálculo determinístico em código e LLM restrito à redação; RAG com embeddings BGE-m3 locais e Qdrant. Sincronização incremental de SQL Server para PostgreSQL com Change Tracking e retentativas.
- **Servidores de jogos (RGS e RNG):** reprocessamento assíncrono de transações por fila, com chave de idempotência; recuperação de rodadas interrompidas; autenticação em dois fatores com TOTP. Django, Node.js, Redis.
- **Plataforma de chatbot, no time fundador:** motores de fluxo de conversa em Go, com estado em Redis e processamento assíncrono em Kafka e RabbitMQ; API Gateway em Node.js com anonimização de dados sensíveis nos logs; autenticação em FastAPI.
- **Sistema de ouvidorias:** migração de monolito Java 7 para microsserviços em Java 17 e Spring Boot, com BFF. Otimização de consultas SQL: relatório de 10 a 15 minutos para menos de 1 minuto.

## Projetos

| Projeto | O que é | Tecnologias |
|---|---|---|
| [position-ingest](https://github.com/zushw/position-ingest) | Recepção de posições de 50 mil veículos simulados: 10 mil por segundo durante 10 minutos, com o banco já cheio e nenhuma posição confirmada perdida, em 4 núcleos e 4 GB. Mede o sistema com e sem a fila, a queda de cada peça e uma melhoria encontrada com pprof. [Medições](https://github.com/zushw/position-ingest/blob/main/docs/load/results.md). | Go, RabbitMQ, MongoDB, Docker Compose, Prometheus, pprof |
| [charge-service](https://github.com/zushw/charge-service) | Serviço de cobrança orientado a eventos: API idempotente, transactional outbox, entrega at-least-once, consumidor idempotente, retry topics, dead letter topic e circuit breaker. Com uma cópia derrubada durante a carga, das 14.990 cobranças nenhuma se perdeu nem foi paga duas vezes no provedor simulado. [Teste de carga](https://github.com/zushw/charge-service/blob/main/docs/load/results.md). | Java 21, Spring Boot, Kafka, PostgreSQL, Resilience4j, Testcontainers, Kubernetes, KEDA |
| [harness](https://github.com/zushw/harness) | Processo para agentes de código com gates mecânicos: hooks, skills, subagentes, verificação de documentação e de testes. | Node.js, Claude Code |
| [external-chatbot](https://github.com/zushw/external-chatbot) | API de mensageria com canal no Telegram: arquitetura limpa, transactional outbox, webhooks e JWT. | Python, Django, Celery, Redis, PostgreSQL |
| [commercial_copilot](https://github.com/zushw/commercial_copilot) | Copiloto comercial com text-to-SQL e RAG: plan-and-execute, busca híbrida (embeddings e full-text) com citação de fontes, row level security por gerente, login com JWT e resposta por SSE, em arquitetura hexagonal. [Medição da busca](https://github.com/zushw/commercial_copilot/blob/master/docs/medicao-busca.md). Em evolução. | Node.js, TypeScript, NestJS, PostgreSQL, pgvector, Redis, Docker |
| [transactional-sms-gateway](https://github.com/zushw/transactional-sms-gateway) | API de SMS transacional com envio assíncrono: idempotência, consentimento auditável, janela de silêncio, máquina de estados de entrega e provedores intercambiáveis, em ports and adapters. | Python, FastAPI, Celery, PostgreSQL, Redis, AWS SQS, Twilio, CloudFormation |

## Tecnologias

- **Linguagens e frameworks:** Python (FastAPI, Django, SQLAlchemy, Celery), Node.js e TypeScript (NestJS, Express), Java (Spring Boot, JPA/Hibernate), Go
- **Mensageria:** Kafka, RabbitMQ, SQS, SNS, BullMQ
- **Dados:** PostgreSQL, MySQL, SQL Server, MongoDB, Redis, Qdrant
- **IA:** sistemas multiagente, RAG, embeddings, text-to-SQL, LangChain, Claude
- **Infraestrutura e observabilidade:** AWS (EC2, ECS, SQS, SNS), Docker, Kubernetes, Terraform, Jenkins, GitHub Actions, CloudWatch, Datadog, Prometheus, Grafana, OpenTelemetry
- **Front-end:** React, Angular, React Native

## Contato

[LinkedIn](https://www.linkedin.com/in/murilocgalina) · Português nativo, inglês avançado
