# Plano de implementação: Mapeamento de fontes e evidências

**Pré-requisitos:**
- Clone completo do fork (sem `--depth`), com o commit base `683762f` na `main`
- `git` e utilitários de shell (`grep`, `find`, `diff`)
- Plugin `adrs-management@fullcycle-claude-marketplace` disponível no Claude Code
- Nenhuma variável de ambiente e nenhuma execução da aplicação

### Fase 1: Cobertura das fontes

**1. Mapa das fontes** - Ler `contexto/LEIA-ME.md` e depois os demais rastros, registrando em `fontes.md` o que cada um cobre e suas limitações, além das áreas do código. A especificação define o conteúdo.

**2. Livro de commits** - Percorrer o histórico até o base e registrar cada commit com data, assunto e tema. Ler o diff sempre que o assunto não bastar para classificar.

**3. Registro de erros da IA** - Criar `erros-da-ia.md` vazio, no formato especificado, para receber o que a conferência encontrar desde o início.

### Fase 2: Rascunho dos plugins

**4. Mapeamento modular** - Rodar `adr-map` com a saída isolada em `rascunho/`.

**5. Candidatos brutos** - Rodar `adr-identify` sobre os módulos mapeados, na mesma pasta, e marcar cada arquivo como rascunho não conferido.

### Fase 3: Inventário conferido

**6. Evidências por tema** - Montar `inventario.md` conferindo cada afirmação no git e nas fontes, separando fato de motivo e ordenando por data.

**7. Mudanças desfeitas** - Registrar em `mudancas-desfeitas.md` o que foi adotado e depois removido, com entrada e saída.

**8. Divergências e lacunas** - Registrar em `divergencias-e-lacunas.md` onde as fontes discordam e o que nenhuma delas responde.

**9. Revisão dos erros** - Completar `erros-da-ia.md` com o que a conferência desmentiu no rascunho, removendo dele os hashes inexistentes. Se nada for encontrado, o registro permanece vazio.

### Fase 4: Retrato do HEAD

**10. Componentes, containers e integrações** - Ler o código e a configuração do HEAD e registrar em `retrato-head.md` pessoas, componentes, containers e integrações.

**11. Dados e interfaces** - Completar o retrato com o modelo de dados resultante das migrations e com as interfaces expostas.

**12. Fechamento** - Rodar as conferências da especificação sobre a pasta inteira e corrigir o que falhar antes do commit final.
