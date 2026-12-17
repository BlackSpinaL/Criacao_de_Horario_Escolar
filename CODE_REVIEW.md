# Relatório de revisão técnica

## Escopo efetivamente revisado

Foram inspecionados os módulos Python do ZIP, com foco no motor CP-SAT, conexão SQLAlchemy, geração e restauração de versões, disponibilidade dos professores, painel de pendências, exportação da disponibilidade e administração de anos letivos.

## Correções implementadas

1. **Geração não destrutiva:** `gerar_grade()` agora calcula a solução em memória e não apaga a grade vigente.
2. **Persistência atômica:** `salvar_geracao()` substitui a grade e registra a versão na mesma transação. Se o INSERT do histórico falhar, a transação inteira é revertida.
3. **Conflitos temporais:** conflitos de professores e turmas consideram dia e sobreposição real de intervalos, e não apenas igualdade do ID de horário. Isso cobre grades distintas e aulas com durações diferentes.
4. **Criação idempotente dos horários:** o gerador completa os horários ausentes; a migração adiciona índice único para impedir duplicidade concorrente.
5. **Disponibilidade por ano:** leitura e exclusão de restrições são limitadas ao ano letivo ativo.
6. **Envio sem restrições:** criada a tabela `disponibilidade_envios`, para distinguir professor que ainda não respondeu daquele que marcou todos os horários como disponíveis.
7. **Otimização:** o CP-SAT minimiza janelas diárias dos professores. O limite diário de aulas é opcional, pois o cadastro atual não contém um parâmetro institucional.
8. **Restauração segura:** a versão é consultada pelo ID e ano letivo, e as referências a atividades/horários são verificadas antes da substituição.
9. **Pendências:** a matriz considera grupos de opção como alternativas, em vez de somar todas as opções como obrigatórias; o painel usa o registro de envio para contar respostas.
10. **Exportação:** a planilha de disponibilidade preenchida agora contém as marcações atuais, em vez de reutilizar o arquivo em branco.
11. **Consultas administrativas:** contagens de anos letivos foram consolidadas em uma consulta, eliminando o padrão N+1 da página de gerenciamento.
12. **Configuração:** em produção, a aplicação não inicia silenciosamente com SQLite local se os Secrets do banco estiverem ausentes.
13. **Erros:** mensagens de erro nas operações revisadas não exibem diretamente detalhes internos do banco; detalhes vão para os logs.
14. **Compatibilidade:** versão mínima do Streamlit elevada para suportar `st.Page` e `st.navigation`.

## Pontos que dependem de decisão ou estrutura adicional

- **Salas:** o schema atual não apresenta entidades de salas/ambientes nem associação de atividade a sala. Não há como validar disponibilidade de salas sem modelar esses dados.
- **Carga diária:** não há campo de limite diário por professor. O limite foi disponibilizado como parâmetro opcional na tela, sem inventar uma regra institucional.
- **Matriz e eletivas:** há grupos de opção, mas a estrutura de atribuições não registra explicitamente qual alternativa foi escolhida. O painel deixa de sinalizar cada alternativa opcional como falta obrigatória; uma auditoria completa exige persistir a escolha.
- **Disponibilidade por posição:** o formulário agrega algumas grades em um quadro por turno/posição. Como há horários com durações distintas, a coordenação deve confirmar se a disponibilidade deve ser definida por posição ou por intervalo real. O solver, por sua vez, verifica conflitos usando os intervalos reais.
- **Validação no banco:** o ZIP não contém uma definição completa/migration original de todas as tabelas. A migração fornecida é aditiva e cobre a nova tabela e índices necessários, mas deve ser aplicada no banco real após backup.
- **Execução integrada:** o ambiente desta revisão não tinha OR-Tools nem acesso ao Supabase. Portanto, foi possível compilar os módulos e executar testes da planilha, mas não executar uma geração real contra a base escolar.

## Antes de publicar

1. Faça backup do Supabase.
2. Confira duplicidades de `(grade_id, dia, ordem)` usando a consulta comentada no início/final da migração.
3. Execute `migrations/001_disponibilidade_envios_e_indices.sql`.
4. Configure `[database].url` em Streamlit Secrets.
5. Faça deploy em homologação e gere uma grade de teste antes de substituir a versão de produção.
