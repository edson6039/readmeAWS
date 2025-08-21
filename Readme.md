# RELATÓRIO DE IMPLEMENTAÇÃO DE SERVIÇOS AWS

Data: 21/08/2025
Empresa: Abstergo Industries
Responsável: Edson Augusto

## Introdução

Este relatório apresenta o processo de implementação de ferramentas na empresa Abstergo, realizado por Edson Augusto. O objetivo do projeto foi elencar 3 serviços AWS, com a finalidade de realizar a diminuição de custos imediatos.

## Descrição do Projeto

O projeto de implementação de ferramentas foi divido em 3 serviços, cada uma com seus objetivos específicos. No texto a seguir, serão descritas os serviços do projeto.

1. Amazon S3 (Simple Storage Service) com S3 Intelligent-Tiering

- Como reduz os custos:
Em vez de manter todos os dados em armazenamento de alto custo, o S3 Intelligent-Tiering move automaticamente os arquivos pouco acessados para camadas mais baratas, sem impacto na disponibilidade.
Isso elimina a necessidade de a equipe TI ficar monitorando o uso manualmente.

- Principais ganhos:
Redução significativa no gasto com armazenamento de dados científicos, documentos regulatórios e históricos de pesquisa.
Escalabilidade automática para lidar com picos de volume de dados.
Alta durabilidade, garantindo segurança sem custos extras de backup físico.

2. Amazon EC2 com Auto Scaling e Savings Plans

- Como reduz os custos:
O Auto Scaling ajusta automaticamente a quantidade de servidores (instâncias) de acordo com a demanda real — menos gasto quando há baixa utilização.
Com Savings Plans, a empresa pode economizar até 72% no custo de processamento ao se comprometer com um uso previsível por 1 ou 3 anos.

- Principais ganhos:
Redução no gasto de infraestrutura para rodar simulações farmacêuticas, ERP da empresa, ou sistemas de controle de estoque.
Flexibilidade para aumentar capacidade apenas em horários de pico.
Mais eficiência, pagando apenas pelo que realmente usa.

3. Amazon RDS (Relational Database Service)

- Como reduz os custos:
Gerencia bancos de dados relacionais sem que a empresa precise manter equipe grande de DBA para tarefas operacionais (backup, patching, atualização).
Oferece modelos de cobrança sob demanda e instâncias reservadas, permitindo otimizar custos.

- Principais ganhos:
Menos gasto com licenciamento e manutenção de servidores próprios.
Escalabilidade para lidar com aumento de dados clínicos e registros de pacientes.
Mais foco da equipe interna em análise de dados e inovação, em vez de administração de infraestrutura.