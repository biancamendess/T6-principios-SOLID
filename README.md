# RGAs = *202426610046* e * 202426610002

# Trabalho: Servico de Relatorios - InversifyJS (DIP/IoC)

Este projeto implementa um servico HTTP em Node.js e TypeScript utilizando InversifyJS para praticar Inversao de Dependencia (DIP) e Inversao de Controle (IoC). O sistema gera relatorios de dados ficticios, realiza logs e envia e-mails, alternando o comportamento entre os ambientes de desenvolvimento e producao.

## Tecnologias Utilizadas
- Node.js e TypeScript
- InversifyJS (Container IoC)
- Express (Adapter HTTP)
- Winston (Logger)
- Nodemailer (Mailer)
- FakerJS (Gerador de dados)

## Estrutura do Projeto
- src/domain: Contem as interfaces (Logger, Mailer, ReportService) e erros de dominio.
- src/infra: Contem as implementacoes concretas utilizando bibliotecas externas (Winston e Nodemailer).
- src/http: Contem o ReportController que atua como adapter para o Express.
- src/di: Contem a configuracao do container Inversify e definicao dos tipos.

## Requisitos de Ambiente
Crie um arquivo .env na raiz do projeto com as seguintes chaves:
- APP_ENV: dev ou prod
- APP_PORT: Porta do servidor (ex: 3000)
- SMTP_HOST, SMTP_PORT, SMTP_USER, SMTP_PASS: Dados para envio em modo producao.

## Instrucoes de Execucao

1. Instalar dependencias:
npm install

2. Rodar em modo de desenvolvimento:
npm run dev

## Comportamento por Ambiente

Modo dev:
- Logger: Saida no console com cores.
- Mailer: Utiliza conta Ethereal Email (gera link de visualizacao no terminal).

Modo prod:
- Logger: Salva logs no arquivo app.log.
- Mailer: Utiliza o servidor SMTP real configurado no .env.

## Rota de Uso
GET /relatorio/:n?email=destino@email.com
O parametro n define a quantidade de registros (minimo 1, maximo 10).