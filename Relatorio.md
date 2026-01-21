# RELATÓRIO DE IMPLEMENTAÇÃO DE SERVIÇOS AWS

**Data:** 21 de janeiro de 2026  
**Empresa:** Abstergo Industries  
**Responsável:** Kenji Kiyamu  

## Introdução
Este relatório apresenta o processo de implementação de ferramentas na empresa **Abstergo Industries**, realizado pelo especialista responsável. O objetivo do projeto foi elencar 3 serviços AWS com a finalidade de realizar a diminuição de custos imediatos e modernizar a infraestrutura de dados para o setor farmacêutico.

## Descrição do Projeto
O projeto foi estruturado para otimizar o armazenamento de dados regulatórios, reduzir custos de processamento laboratorial e garantir a proteção de ativos intelectuais. As etapas seguidas foram:

### Etapa 1: Otimização de Armazenamento
* **Nome da ferramenta:** AWS S3 Intelligent-Tiering
* **Foco da ferramenta:** Redução de custos em dados de longa retenção.
* **Descrição de caso de uso:** Automatização da gestão de ciclo de vida de arquivos de ensaios clínicos e registros históricos, movendo-os para camadas de custo reduzido sem perda de disponibilidade.

### Etapa 2: Processamento de P&D de Baixo Custo
* **Nome da ferramenta:** Amazon EC2 Spot Instances
* **Foco da ferramenta:** Alta performance com custo reduzido.
* **Descrição de caso de uso:** Execução de simulações de bioinformática e triagem virtual de moléculas, aproveitando a capacidade ociosa da AWS com economia de até 90% em comparação ao modelo sob demanda.

### Etapa 3: Governança e Backup Centralizado
* **Nome da ferramenta:** AWS Backup
* **Foco da ferramenta:** Continuidade de negócios e conformidade.
* **Descrição de caso de uso:** Centralização das políticas de proteção de dados para os sistemas de manufatura (ERP) e bancos de dados de fórmulas, utilizando armazenamento "Cold" para backups de conformidade (retenção de 10+ anos).

---

## Projeção de Economia Mensal

| Serviço Implementado | Custo Anterior (Est.) | Novo Custo (Est.) | Economia Real (%) |
| :--- | :--- | :--- | :--- |
| **S3 Intelligent-Tiering** | $2.000,00 | $1.200,00 | **~40%** |
| **EC2 Spot Instances** | $5.000,00 | $1.000,00 | **~80%** |
| **AWS Backup** | $1.500,00 | $900,00 | **~40%** |

---

## Plano de Migração de Banco de Dados (RDS)
Para a transição do ambiente on-premise para a nuvem, foi definido o seguinte roteiro:

1.  **Avaliação:** Uso do *AWS SCT* para mapear esquemas de bancos de dados de fórmulas.
2.  **Replicação:** Implementação do *AWS DMS* para sincronização em tempo real sem interrupção da produção (Zero Downtime).
3.  **Cutover:** Validação de integridade de dados e alteração de apontamento de DNS para o ambiente AWS RDS.

## Conclusão
A implementação de ferramentas na empresa **Abstergo Industries** tem como esperado uma redução drástica no CAPEX e OPEX, além de elevar os padrões de segurança exigidos pelo setor. Recomenda-se a continuidade da utilização das ferramentas implementadas e a exploração de serviços de IA como o *Amazon SageMaker* para acelerar a descoberta de novos fármacos.

---
**Assinatura do Responsável pelo Projeto:**

*Especialista Cloud Responsável*  
Kenji Kiyamu
