# Modelo de Banco de Dados - ConformaDPO

## users
- id
- nome
- email
- senha_hash
- perfil
- ativo
- criado_em

## companies
- id
- razao_social
- nome_fantasia
- cnpj
- tipo
- responsavel_legal
- email
- telefone
- status_conformidade
- percentual_conformidade

## company_users
- id
- user_id
- company_id

## checklists
- id
- empresa_id
- categoria
- titulo
- status

## checklist_items
- id
- checklist_id
- pergunta
- resposta
- observacao
- pontuacao

## action_plans
- id
- empresa_id
- titulo
- descricao
- prioridade
- responsavel
- prazo
- status

## risks
- id
- empresa_id
- titulo
- probabilidade
- impacto
- nivel
- mitigacao
- status

## evidences
- id
- empresa_id
- nome_arquivo
- tipo
- caminho
- enviado_por

## reports
- id
- empresa_id
- tipo
- data_geracao
- arquivo