# PRD — ConformaDPO

## 1. Visão Geral

O ConformaDPO é uma plataforma web SaaS para DPOs, consultorias e empresas gerenciarem conformidade com LGPD, Provimento CNJ 213, gestão de riscos, evidências, planos de ação, relatórios e portal do cliente.

## 2. Público-alvo

- DPOs autônomos
- Consultorias LGPD
- Empresas com encarregado de dados
- Cartórios
- Escolas
- Clínicas
- Prestadores de serviço de TI

## 3. Objetivo do Produto

Centralizar em uma única plataforma:

- Cadastro de empresas/clientes
- Diagnóstico LGPD
- Diagnóstico Provimento 213
- Matriz de riscos
- Plano de ação
- Evidências
- Relatórios
- Gestão documental
- Portal do cliente
- Logs de auditoria

## 4. Perfis de Usuário

| Perfil | Descrição |
|---|---|
| Super Admin | Acesso total à plataforma |
| DPO | Gerencia empresas vinculadas |
| Consultor | Atua em projetos específicos |
| Cliente Gestor | Visualiza dashboard, relatórios e pendências |
| Cliente Colaborador | Envia evidências e responde tarefas |
| Auditor | Acesso somente leitura |

## 5. MVP Comercial — Versão 1.0

A primeira versão deve ter:

- Login e logout
- Cadastro de empresas
- Cadastro de usuários
- Dashboard
- Checklist LGPD
- Checklist Provimento 213
- Matriz de riscos
- Plano de ação
- Upload de evidências
- Relatórios básicos
- Portal do cliente
- Logs de auditoria

## 6. Módulos

### 6.1 Autenticação
- Login por e-mail e senha
- Sessão segura
- Permissões por perfil
- Futuro MFA

### 6.2 Empresas
- Razão social
- Nome fantasia
- CNPJ
- Tipo de empresa
- Responsável legal
- DPO responsável
- Status da conformidade
- Percentual de adequação

### 6.3 Checklists
- Perguntas por categoria
- Respostas: Sim, Não, Parcial, Não se aplica
- Peso por pergunta
- Observações
- Evidências anexadas
- Cálculo automático de conformidade

### 6.4 Plano de Ação
- Gerado a partir de não conformidades
- Responsável
- Prioridade
- Prazo
- Status
- Evidências

### 6.5 Riscos
- Probabilidade
- Impacto
- Nível calculado
- Mitigação
- Status

### 6.6 Portal do Cliente
- Dashboard próprio
- Download de relatórios
- Upload de evidências
- Acompanhamento de tarefas

## 7. Futuras Funcionalidades

- IA para gerar documentos
- PDF e Word avançado
- Assinatura digital
- Cobrança por assinatura
- API pública
- Notificações por e-mail
- Integração S3/MinIO