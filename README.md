# segurança-do-sistema
# Relatório de Recomendação de Serviços AWS para Segurança
## Farmácia Vitalife

**Data:** 27 de abril de 2026  
**Empresa:** Farmácia Vitalife  
**Responsável:** [Nome do Responsável]

## Introdução

Este relatório apresenta recomendações de implementação de serviços AWS para a Farmácia Vitalife, com foco em aumentar a segurança do sistema de informações. A farmácia, que opera com dados sensíveis de clientes, históricos de medicamentos e informações de pagamento, necessita de uma infraestrutura robusta que atenda aos requisitos de conformidade regulatória (LGPD, HIPAA) e proteja contra ameaças cibernéticas.

## Contexto da Empresa

A Farmácia Vitalife é uma rede de farmácias com 15 unidades físicas e uma plataforma de e-commerce. Atualmente, enfrenta desafios relacionados a:
- Proteção de dados pessoais e médicos dos clientes
- Vulnerabilidades em aplicações web
- Falta de monitoramento centralizado de segurança
- Ausência de criptografia de dados em trânsito e em repouso
- Necessidade de conformidade com regulamentações de saúde

## Recomendações de Serviços AWS

---

### Serviço 1: AWS WAF (Web Application Firewall)

**Nome da ferramenta:** AWS Web Application Firewall (WAF)

**Objetivo:** Proteger aplicações web contra ataques comuns e garantir que apenas tráfego legítimo acesse os sistemas.

**Descrição da Implementação:**

O AWS WAF será implementado na frente da aplicação web da Farmácia Vitalife, atuando como um escudo contra ataques como SQL Injection, Cross-Site Scripting (XSS), DDoS e tentativas de acesso não autorizado. O WAF utiliza regras gerenciadas pela AWS que são constantemente atualizadas para proteger contra novas ameaças.

**Caso de Uso Específico:**

A plataforma de e-commerce da farmácia recebe requisições de clientes para consultar medicamentos, realizar compras e acessar históricos de prescrições. O WAF analisa cada requisição em tempo real, bloqueando padrões suspeitos como:
- Tentativas de injeção de SQL em campos de busca
- Scripts maliciosos em comentários de produtos
- Requisições com padrões de ataque DDoS
- Acesso a áreas administrativas com credenciais inválidas

**Benefícios Esperados:**
- Redução de 95% em ataques web automatizados
- Proteção contra vulnerabilidades OWASP Top 10
- Conformidade com requisitos de segurança regulatória
- Logs detalhados de todas as tentativas de ataque
- Bloqueio em tempo real sem impacto na performance

**Configuração Recomendada:**
- Regras gerenciadas da AWS (Core Rule Set)
- Rate limiting para prevenir força bruta
- Whitelist de IPs confiáveis
- Integração com CloudWatch para alertas

---

### Serviço 2: AWS Secrets Manager

**Nome da ferramenta:** AWS Secrets Manager

**Objetivo:** Gerenciar, armazenar e rotacionar credenciais e segredos de forma segura e centralizada.

**Descrição da Implementação:**

O AWS Secrets Manager será implementado para armazenar de forma segura todas as credenciais críticas da Farmácia Vitalife, como senhas de banco de dados, chaves de API, certificados SSL e tokens de autenticação. Ao invés de armazenar essas informações em arquivos de configuração ou variáveis de ambiente, elas ficarão criptografadas no Secrets Manager com controle de acesso granular.

**Caso de Uso Específico:**

A farmácia possui integração com múltiplos sistemas: banco de dados de pacientes, sistema de processamento de pagamentos (PCI-DSS), fornecedores de medicamentos e plataforma de telemedicina. Cada integração requer credenciais diferentes. Com o Secrets Manager:

- Credenciais de banco de dados são armazenadas criptografadas
- Rotação automática de senhas ocorre a cada 30 dias
- Apenas aplicações autorizadas podem acessar os segredos
- Histórico de acesso é registrado para auditoria
- Quando um funcionário sai da empresa, suas credenciais são revogadas instantaneamente

**Benefícios Esperados:**
- Eliminação de credenciais em código-fonte
- Rotação automática reduz risco de comprometimento
- Acesso auditado e rastreável
- Conformidade com LGPD e HIPAA
- Redução de tempo de resposta a incidentes

**Configuração Recomendada:**
- Criptografia com AWS KMS
- Rotação automática a cada 30 dias
- Políticas IAM restritivas por aplicação
- Alertas para acessos suspeitos

---

### Serviço 3: AWS CloudTrail + Amazon GuardDuty

**Nome da ferramenta:** AWS CloudTrail e Amazon GuardDuty

**Objetivo:** Monitorar todas as atividades na infraestrutura AWS e detectar ameaças de segurança em tempo real.

**Descrição da Implementação:**

O CloudTrail registra todas as ações realizadas na conta AWS (criação de recursos, modificações, acessos, etc.), enquanto o GuardDuty analisa esses logs e outros dados de segurança para detectar atividades suspeitas e ameaças. Juntos, formam um sistema de detecção e resposta a incidentes.

**Caso de Uso Específico:**

A Farmácia Vitalife precisa estar em conformidade com regulamentações que exigem rastreabilidade completa de quem acessou dados sensíveis e quando. Cenários de proteção incluem:

- Um administrador tenta modificar políticas de segurança fora do horário comercial → GuardDuty detecta e alerta
- Um funcionário desligado tenta acessar dados de clientes → CloudTrail registra a tentativa, GuardDuty identifica como anômala
- Múltiplas tentativas de login falhadas em uma conta → Sistema detecta possível ataque de força bruta
- Transferência inusitada de dados para IP externo → GuardDuty identifica como exfiltração potencial
- Alteração não autorizada em configurações de backup → CloudTrail fornece auditoria completa

**Benefícios Esperados:**
- Visibilidade completa de todas as atividades
- Detecção automática de ameaças 24/7
- Conformidade com requisitos de auditoria
- Resposta rápida a incidentes
- Investigação forense completa

**Configuração Recomendada:**
- CloudTrail com armazenamento em S3 criptografado
- GuardDuty habilitado em todas as regiões
- Integração com SNS para alertas em tempo real
- Dashboard centralizado no CloudWatch
- Retenção de logs por 2 anos para auditoria

---

## Arquitetura de Segurança Integrada
## Benefícios Combinados

A implementação integrada desses três serviços proporciona:

**Segurança em Camadas:**
- WAF protege a camada de aplicação
- Secrets Manager protege credenciais
- CloudTrail + GuardDuty monitoram toda a infraestrutura

**Conformidade Regulatória:**
- LGPD: Proteção de dados pessoais de clientes
- HIPAA: Proteção de informações de saúde
- PCI-DSS: Segurança de dados de pagamento

**Detecção e Resposta:**
- Identificação rápida de ameaças
- Investigação forense completa
- Redução do tempo de resposta a incidentes

**Redução de Riscos:**
- Prevenção de roubo de dados
- Proteção contra ataques cibernéticos
- Minimização de impacto de incidentes

---

## Plano de Implementação

| Fase | Atividade | Duração | Responsável |
|------|-----------|---------|-------------|
| 1 | Configuração do AWS WAF | 1 semana | Equipe de Segurança |
| 2 | Implementação do Secrets Manager | 1 semana | Equipe DevOps |
| 3 | Ativação CloudTrail + GuardDuty | 3 dias | Equipe de Segurança |
| 4 | Testes e validação | 1 semana | QA + Segurança |
| 5 | Treinamento da equipe | 3 dias | Gestão |
| 6 | Produção | 2 dias | Equipe DevOps |

---

## Conclusão

A implementação dos serviços AWS WAF, Secrets Manager e CloudTrail + GuardDuty na Farmácia Vitalife estabelecerá uma infraestrutura de segurança robusta e em conformidade com regulamentações do setor de saúde. Esses serviços trabalham em conjunto para proteger dados sensíveis de clientes, prevenir ataques cibernéticos e fornecer visibilidade completa sobre todas as atividades na infraestrutura.

Recomenda-se a implementação imediata desses serviços, seguida de monitoramento contínuo e ajustes conforme necessário. A segurança deve ser uma prioridade contínua, com revisões regulares das políticas e atualizações das regras de proteção.

---

## Anexos

- Documentação técnica AWS WAF
- Guia de configuração Secrets Manager
- Procedimentos de resposta a incidentes
- Checklist de conformidade LGPD/HIPAA
- Planilha de custos estimados

---

## Assinatura

**Responsável pelo Projeto:**

_________________________________

[Nome do Responsável pelo Projeto]

Data: ___/___/_____

---

**Versão:** 1.0  
**Última atualização:** 27 de abril de 2026
