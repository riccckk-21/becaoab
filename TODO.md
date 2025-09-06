# TODO - Site de Estudos de Direito

## Melhorias Solicitadas (Atualizadas)

### 🔹 1. Experiência do Usuário (UX/UI)
- [ ] Menu de navegação: adicionar scroll suave (smooth scrolling) e realce visual para a página atual
- [ ] Feedbacks visuais: incluir microinterações (animações leves ao clicar em botões, hover com transições suaves)
- [ ] Dark Mode: oferecer modo automático que acompanha as preferências do sistema operacional
- [ ] Tipografia: variar pesos da fonte Poppins (light, regular, bold) para criar hierarquia visual
- [ ] Acessibilidade: contraste das cores, textos alternativos (alt), navegação por teclado

### 🔹 2. Estrutura e Organização
- [ ] Resumos (resumos.html): permitir filtros por disciplina ou tema e campo de busca
- [ ] Disciplinas (disciplinas.html): transformar os cards em links reais para páginas dedicadas de cada matéria
- [ ] Questões (questoes.html): incluir explicação após resposta, não só certo/errado
- [ ] Cronograma (cronograma.html): adicionar cores personalizadas para cada disciplina, visualização semanal/mensal, drag & drop

### 🔹 3. Performance e Código
- [ ] Minificação: minificar CSS e JS para carregamento mais rápido
- [ ] Lazy loading: para imagens e ícones
- [ ] Componentização: separar scripts por função (quiz.js, cronograma.js, resumos.js)
- [ ] CSS organizado: usar variáveis de cor no :root para consistência entre light/dark mode

### 🔹 4. Funcionalidades Futuras
- [ ] Login e sincronização: backend simples (Node.js ou Firebase) para salvar progresso em nuvem
- [ ] Flashcards e fichamentos: ferramenta leve para revisão rápida
- [ ] Calculadora de prazos processuais: diferencial prático
- [ ] Exportação: cronograma para PDF e integração com Google Calendar
- [ ] Gamificação: ranking de pontos, medalhas e conquistas

### 🔹 5. Testes e Qualidade
- [ ] Testes de acessibilidade: usar Lighthouse para medir contraste, performance e SEO
- [ ] Testes de carga: simular acessos múltiplos
- [ ] Testes automatizados básicos: Jest para validar funções JS

## Etapas do Plano Original
- [x] 1. Configurar projeto Next.js com Tailwind CSS no diretório atual
- [x] 2. Criar estrutura de pastas: /src/app, /src/components, /src/styles, /public (já existe)
- [x] 3. Desenvolver página inicial (Home) com boas-vindas, destaques e botão "Começar a Estudar"
- [x] 4. Criar seção Disciplinas Jurídicas com cards organizados por áreas
- [x] 5. Implementar seção Resumos e Mapas Mentais com layout tipo Pinterest
- [x] 6. Desenvolver seção Questões e Simulados com interface de quiz
- [x] 7. Criar Cronograma de Estudos com planner digital
- [x] 8. Adicionar Ferramentas: flashcards, fichamento, dicionário, etc.
- [x] 9. Implementar Área do Estudante (login opcional)
- [x] 10. Adicionar seção Inspiração e Motivação
- [x] 11. Aplicar estilo visual: paleta pastéis, tipografia suave (Poppins), ícones flat, modo escuro
- [x] 12. Garantir responsividade para mobile, tablet e desktop

## Progresso
- Etapa atual: 1. Experiência do Usuário (UX/UI)
