# OSflex

Sistema web de gestão de ordens de serviço que desenvolvi para a assistência técnica da 2flex Telecom. Está em produção e substituiu a planilha que controlava a manutenção de máquinas de fusão de fibra óptica, OTDRs e clivadores.

![Painel com ordens abertas, entradas, entregas e pendências](telas/painel.png)

> O código é privado. Este repositório apresenta o projeto, e todas as telas usam clientes, ordens e valores fictícios.

## O problema

Cada equipamento passa por recepção, bancada, financeiro e expedição. Com a planilha, a equipe precisava perguntar em que etapa ele estava, quem deveria agir e se o cliente já tinha aprovado o orçamento. O cliente, por sua vez, só sabia do andamento entrando em contato.

## A solução

- **Equipe:** acompanha cada ordem em 9 etapas, com prazos, estoque, orçamento, documentos em PDF e histórico de alterações.
- **Cliente:** abre a ordem pelo portal e consulta o andamento com um código, sem precisar de cadastro.
- **Parceiro:** acompanha as ordens dos clientes que indicou.

Quando a etapa muda, o cliente pode ser avisado por WhatsApp e e-mail.

## Telas

**Quadro das ordens.** Cada coluna é uma etapa, e as cores indicam a situação do prazo.

![Quadro kanban com as ordens por etapa](telas/kanban.png)

**Pendências.** A fila mostra primeiro o que está mais atrasado e indica o próximo passo.

![Fila de pendências ordenada por urgência](telas/pendencias.png)

**Ordem de serviço.** Reúne andamento, orçamento, peças, documentos, fotos e rastreio.

![Tela de uma ordem de serviço na etapa de manutenção](telas/ordem.png)

**Portal do cliente.** Mostra a situação atual e a etapa do atendimento.

![Portal em que o cliente consulta a ordem pelo código](telas/portal-cliente.png)

## Fluxo da ordem

Aguardando chegada → Entrada → Diagnóstico → Aguardando aprovação → Aguardando peças → Manutenção → Aguardando pagamento → Em envio → **Entregue**

Se o cliente recusar o orçamento ou não responder, a ordem é encerrada com o motivo registrado.

## Arquitetura

```mermaid
flowchart LR
  U[Equipe, clientes e parceiros] --> R
  subgraph Flask
    R[Rotas por módulo] --> S[Regras de negócio]
    R --> T[Telas Jinja2]
  end
  S --> DB[(PostgreSQL)]
  S --> PDF[Documentos em PDF]
  S --> W[WhatsApp e e-mail]
  S --> C[API dos Correios]
```

As rotas são divididas em blueprints, um por módulo. As regras de negócio ficam em uma camada de serviços, usada tanto pela tela da ordem quanto pelo quadro.

| Parte | Tecnologia |
|---|---|
| Back-end | Python, Flask, Gunicorn |
| Banco de dados | PostgreSQL em produção, SQLite em desenvolvimento e testes |
| Interface | Jinja2, CSS e JavaScript sem framework |
| Integrações | Evolution API (WhatsApp), SMTP e API dos Correios |
| Documentos | ReportLab |
| Execução | Docker Compose |
| Testes | pytest, com mais de 390 testes automatizados |

## Decisões técnicas

**Estoque ligado à etapa da ordem.** A peça sai do estoque quando o orçamento é aprovado e volta se a ordem for encerrada sem conclusão. A baixa acontece na mesma transação da mudança de etapa. No PostgreSQL, a linha da peça é bloqueada durante a operação, para que duas ordens não usem a mesma unidade.

**Falha no aviso não impede o trabalho.** WhatsApp e e-mail são enviados em paralelo, e o resultado de cada canal é registrado. Se um deles falhar, a etapa continua salva e a equipe vê o que não foi enviado.

**Migração segura na inicialização.** O sistema roda com mais de um processo. Uma trava no PostgreSQL impede que dois deles alterem a estrutura do banco ao mesmo tempo.

**Histórico preservado.** Os registros da planilha antiga podem ser importados e continuam disponíveis para consulta.

## Meu papel

Fui o único desenvolvedor do projeto, do levantamento das regras com a assistência técnica à interface, ao banco de dados, às integrações e à publicação. Trabalhar também na bancada me ajudou a entender o processo antes de transformá-lo em sistema.

O desenvolvimento foi assistido por IA, com o Claude Code. Defini as regras de negócio e as prioridades, acompanhei as entregas e usei os testes automatizados e a rotina da assistência técnica para validar o resultado.

## Contato

João Paulo Cordeiro · [LinkedIn](https://www.linkedin.com/in/jo%C3%A3o-paulo-da-silva-cordeiro-575b5b296)
