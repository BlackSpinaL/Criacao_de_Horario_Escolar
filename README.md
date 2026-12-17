# Sistema de Criação de Grade Horária Escolar

Aplicação de apoio à coordenação escolar para cadastro de professores, turmas,
matrizes curriculares, atribuições, disponibilidade, geração e exportação de
grades horárias.

**Stack:** Python, Streamlit, OR-Tools CP-SAT, SQLAlchemy e PostgreSQL/Supabase.

## Publicação no Streamlit Community Cloud

1. Configure o repositório e a branch no Streamlit Community Cloud.
2. Em **App settings → Secrets**, configure:

```toml
[database]
url = "postgresql://USUARIO:SENHA@HOST:6543/postgres?sslmode=require"
```

Use preferencialmente a URL do pooler de conexão do Supabase (transaction/session
pooling conforme a configuração do projeto). Nunca publique a senha, a chave
`service_role` ou credenciais em arquivos versionados.

3. Antes de publicar esta versão, execute o SQL de
   `migrations/001_disponibilidade_envios_e_indices.sql` no SQL Editor do Supabase.
   A migração cria o registro de envio de disponibilidade e índices para consultas.
4. Confirme que o banco contém o schema e os dados do sistema.
5. Publique `app.py` como arquivo principal.

## Execução local

Para desenvolvimento local com SQLite:

- Defina `APP_ENV=development` no ambiente.
- Execute `pip install -r requirements.txt`.
- Execute `streamlit run app.py`.

Para usar Supabase localmente, configure `DATABASE_URL` ou `.streamlit/secrets.toml`
com a mesma estrutura acima. Não versione arquivos de secrets.

## Alterações técnicas desta revisão

- O solver não substitui mais a grade vigente durante o cálculo.
- A grade atual e o registro da versão são gravados em uma única transação.
- A restauração de versão valida se atividades e horários ainda existem.
- A criação de horários completa lacunas sem duplicar horários já cadastrados.
- Conflitos de professores e turmas consideram sobreposição real de intervalos,
  inclusive quando grades diferentes possuem IDs de horário distintos.
- Restrições de disponibilidade são filtradas pelo ano letivo ativo.
- A disponibilidade enviada é registrada separadamente das restrições, permitindo
  distinguir um formulário não respondido de um formulário com todos os horários
  disponíveis.
- A otimização penaliza janelas dos professores.
- O limite diário de aulas é opcional e só deve ser ativado quando a escola definir
  formalmente esse parâmetro.
- O painel de pendências considera alternativas de matriz curricular como opções,
  não como componentes obrigatórios simultâneos.
- A planilha de disponibilidade preenchida exporta as marcações atuais.

## Regras e limitações que exigem decisão da escola

- O banco atual não possui cadastro de salas/ambientes, portanto não é possível
  validar disponibilidade ou conflitos de salas.
- Não há parâmetro institucional persistido para máximo diário de aulas por
  professor. O gerador oferece um limite opcional informado na tela.
- A matriz contém componentes em grupos de opção. A validação de qual alternativa
  foi efetivamente escolhida precisa de uma regra/campo de negócio explícito para
  ser auditada integralmente.
- A disponibilidade é apresentada por turno e posição de aula. Como existem
  grades com durações e horários diferentes, a coordenação deve confirmar se a
  regra desejada é por posição ou por intervalo real antes de alterar o formulário.

## Verificações

Compile os módulos:

```bash
python -m compileall -q .
```

Instale dependências de desenvolvimento e execute testes:

```bash
pip install -r requirements-dev.txt
pytest -q
ruff check .
```
