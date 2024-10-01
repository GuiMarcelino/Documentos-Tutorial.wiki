# 📋 Checklist de Perguntas para o Product Owner (PO) e Backend


## 1. Perguntas para o PO sobre Regras de Negócio e Funcionalidades

### 1.1. Contexto da Funcionalidade
- **Qual é o problema que essa funcionalidade está resolvendo?**
  - **Exemplo 1**: O operador precisa de uma interface para criar exames na unidade em que trabalha.
  - **Exemplo 2**: O médico precisa laudar, editar e recusar exames apenas da unidade em que está registrado.

- **Quais são os objetivos principais dessa funcionalidade?**
  - **Exemplo 1**: Permitir que o operador crie exames na sua unidade sem acesso a outras unidades.
  - **Exemplo 2**: Fornecer ao médico um controle mais preciso sobre os exames da sua unidade, garantindo que ele não acesse exames de outras unidades.

- **Quem é o usuário-alvo dessa funcionalidade? (Persona)**
  - **Exemplo 1**: Operadores que criam exames para a unidade em que estão registrados.
  - **Exemplo 2**: Médicos que laudem e editem exames de pacientes da sua unidade.

- **Como essa funcionalidade impacta a jornada do usuário?**
  - **Exemplo 1**: O operador tem um fluxo de trabalho mais ágil ao criar exames, já que as restrições de unidade evitam erros de acesso.
  - **Exemplo 2**: O médico trabalha de forma mais eficiente, sabendo que só visualiza exames da sua unidade, melhorando a segurança dos dados.

### 1.2. Regras de Negócio
- **Quais são as principais regras de negócio que precisamos seguir?**
  - **Exemplo 1**: O operador só pode criar exames para pacientes da sua própria unidade.
  - **Exemplo 2**: O médico só pode laudar, editar ou recusar exames que pertencem à sua unidade de trabalho.

- **Existem exceções ou condições específicas que precisamos lidar?**
  - **Exemplo 1**: Operadores que trabalham em mais de uma unidade precisam escolher qual unidade estão representando ao criar o exame.
  - **Exemplo 2**: Se o médico estiver vinculado a mais de uma unidade, ele precisa selecionar a unidade ao laudar o exame.

- **Existem dependências com outras áreas do sistema?**
  - **Exemplo 1**: O sistema de exames precisa garantir que a unidade do exame corresponda à unidade do operador.
  - **Exemplo 2**: A funcionalidade de permissões precisa estar corretamente configurada para evitar que médicos visualizem exames de outras unidades.

### 1.3. Critérios de Aceitação
- **Quais são os critérios claros de aceitação para esta história?**
  - **Exemplo 1**: O operador consegue criar exames apenas na unidade em que está registrado, com validação correta de unidade.
  - **Exemplo 2**: O médico só pode editar, laudar ou recusar exames que estão na sua unidade de atuação.

- **Qual é o comportamento esperado em diferentes cenários (sucesso e erro)?**
  - **Exemplo 1**: Sucesso: O exame é criado na unidade correta do operador. Erro: Tentativa de criar exame em outra unidade resulta em mensagem de erro.
  - **Exemplo 2**: Sucesso: O médico lauda ou recusa um exame da sua unidade. Erro: O médico tenta acessar um exame de outra unidade e é bloqueado.

- **Quais cenários de uso alternativos devem ser considerados?**
  - **Exemplo 1**: O operador pode transferir um exame para outra unidade, desde que tenha permissões específicas para isso.
  - **Exemplo 2**: O médico pode solicitar acesso temporário a exames de outra unidade em casos de emergência, mas com uma justificativa.

### 1.4. Fluxo de Dados e Integrações
- **Quais dados são processados ou armazenados?**
  - **Exemplo 1**: Dados do exame, como tipo, data, status, e a unidade onde o exame foi criado.
  - **Exemplo 2**: Laudo médico, status do exame, e unidade onde o médico está autorizado a operar.

- **Quais integrações com APIs externas ou bancos de dados precisamos considerar?**
  - **Exemplo 1**: A validação da unidade do paciente pode ser feita via API de cadastro de pacientes.
  - **Exemplo 2**: Laudos de exames podem ser integrados com um sistema externo de prontuários eletrônicos, limitado à unidade do médico.

- **Como os dados são validados ou transformados?**
  - **Exemplo 1**: O sistema deve validar que o operador está criando o exame para a unidade correta, comparando com o registro do operador.
  - **Exemplo 2**: O laudo é validado para garantir que o médico está operando dentro da unidade correta e tem as permissões necessárias.

### 1.5. Cenários de Uso
- **Quais são os principais cenários de uso que devemos considerar?**
  - **Exemplo 1**: O operador cria um exame na unidade "X", e o sistema bloqueia qualquer tentativa de criação fora dessa unidade.
  - **Exemplo 2**: O médico lauda um exame que pertence à unidade "Y", garantindo que o exame não pode ser laudado por médicos de outras unidades.

- **O que acontece se um cenário inesperado ocorrer? (exemplo: falha de API, dados inválidos)**
  - **Exemplo 1**: Se o sistema de validação da unidade do operador estiver fora do ar, o exame será salvo como "pendente de validação de unidade".
  - **Exemplo 2**: Se o médico tentar laudar um exame de outra unidade, o sistema deve exibir uma mensagem de erro e impedir a ação.

- **Quais são os riscos de não cobrir certos cenários?**
  - **Exemplo 1**: Exames podem ser criados em unidades erradas, gerando relatórios inconsistentes e problemas de controle.
  - **Exemplo 2**: Médicos podem ter acesso indevido a exames de outras unidades, violando regras de confidencialidade e segurança.

### 1.6. Evolução e Impacto no Produto
- **Como essa funcionalidade impacta o produto no longo prazo?**
  - **Exemplo 1**: A capacidade de limitar a criação de exames por unidade aumentará a segurança e controle de dados, evitando erros operacionais.
  - **Exemplo 2**: Médicos terão um controle mais restrito, o que melhora a gestão de exames e evita acessos indevidos, melhorando a conformidade com normas de segurança.

- **Existem outras funcionalidades que dependem desta?**
  - **Exemplo 1**: O sistema de permissões de usuário depende da correta atribuição de unidade para operadores.
  - **Exemplo 2**: O sistema de auditoria depende da rastreabilidade das ações de médicos dentro de suas unidades.

- **Que métricas ou KPIs medem o sucesso dessa funcionalidade?**
  - **Exemplo 1**: Quantidade de exames criados corretamente na unidade de origem e redução de erros de criação em unidades erradas.
  - **Exemplo 2**: Número de exames laudados corretamente na unidade do médico e redução de acessos não autorizados a exames.

---

## 2. Perguntas Técnicas para Mim (Backend)

### 2.1. Migração de Dados
- **Há migração de dados envolvida?**
  - **Exemplo 1**: Sim, a tabela `exams` precisa de uma nova coluna para armazenar a unidade de criação do exame.
  - **Exemplo 2**: Sim, a tabela `users` precisará incluir uma relação com a tabela `unidades`, para registrar a unidade de cada usuário.

- **Se sim, para quais tabelas?**
  - **Exemplo 1**: A tabela `exams` receberá uma nova coluna `unidade_id` para identificar a unidade de origem do exame.
  - **Exemplo 2**: A tabela `users` receberá uma chave estrangeira para a tabela `unidades`.

- **Como garantir que a migração seja feita com segurança e sem impacto no sistema?**
  - **Exemplo 1**: Utilizar uma migration transacional para garantir que todas as colunas sejam adicionadas com sucesso, e incluir testes de consistência.
  - **Exemplo 2**: Criar scripts de rollback para reverter a migração em caso de falha, e realizar testes em staging antes da migração em produção.

- **Impacto em Schemas de Banco de Dados:**
  - **Quais tabelas serão afetadas?**
    - **Exemplo 1**: `exams`, que receberá a coluna `unidade_id` para rastrear a unidade onde o exame foi criado.
    - **Exemplo 2**: `users`, para associar os operadores e médicos às suas respectivas unidades.

  - **Precisamos adicionar, alterar ou excluir campos?**
    - **Exemplo 1**: Adicionar o campo `unidade_id` na tabela `exams` para identificar a unidade do exame.
    - **Exemplo 2**: Adicionar um campo `unidade_id` na tabela `users` para associar

### 2.2. Impacto no Sistema
- **Quais partes do sistema serão afetadas?**
  - **Exemplo 1**: A tela de criação de exames para operadores será atualizada para validar a unidade do operador. O operador só poderá criar exames na unidade onde está registrado.
  - **Exemplo 2**: A interface de laudo e edição de exames para médicos será alterada para garantir que o médico só possa acessar e laudar exames de sua unidade.

- **Quais APIs ou serviços backend precisam ser atualizados?**
  - **Exemplo 1**: A API de criação de exames precisará validar que o operador está criando o exame na unidade correta (`unidade_id`), impedindo a criação de exames em unidades onde ele não tem permissão.
  - **Exemplo 2**: A API de edição e laudo de exames deve garantir que o médico só pode laudar ou editar exames da unidade vinculada ao seu `unidade_id`.

- **Alguma outra funcionalidade depende dessa modificação?**
  - **Exemplo 1**: O sistema de relatórios de exames, que precisa filtrar exames criados por unidade, dependerá da nova lógica de unidade aplicada à criação de exames.
  - **Exemplo 2**: O sistema de auditoria, que precisa rastrear quais médicos laudaram ou editaram exames, agora também dependerá da validação de unidade para garantir conformidade com permissões.

- **Quais telas do frontend ou áreas do sistema serão impactadas?**
  - **Exemplo 1**: A tela de criação de exames para operadores, onde a unidade será validada automaticamente e exibida como parte das informações do exame.
  - **Exemplo 2**: A tela de revisão e laudo para médicos, que deve ser ajustada para garantir que eles só vejam e possam laudar exames da sua unidade.

- **Quais models serão afetados?**
  - **Exemplo 1**: O model `Exam` será atualizado com uma nova relação `unidade_id` para vincular o exame à unidade de origem.
  - **Exemplo 2**: O model `User` será modificado para incluir uma chave estrangeira `unidade_id` que relaciona cada médico ou operador à sua unidade.

- **Existe algum script que precisa ser executado?**
  - **Exemplo 1**: Sim, um script para atualizar os registros existentes e garantir que cada exame pré-existente seja associado a uma unidade adequada, com base nos dados históricos de criação.
  - **Exemplo 2**: Sim, um script de migração para atualizar os registros de usuários e associar médicos e operadores às suas respectivas unidades, com validação para evitar registros inválidos.

### 2.3. Usuários e Regras
- **Quais usuários serão impactados por essa funcionalidade?**
  - **Exemplo 1**: Operadores, que só poderão criar exames na unidade em que estão registrados.
  - **Exemplo 2**: Médicos, que só poderão laudar, editar ou recusar exames dentro de sua unidade.

- **Existem regras de permissão ou autenticação específicas?**
  - **Exemplo 1**: Sim, os operadores terão a permissão de criar exames, mas isso estará restrito à unidade onde eles estão alocados.
  - **Exemplo 2**: Sim, os médicos terão permissões para editar e laudar exames, mas apenas para exames que pertencem à sua unidade de trabalho.

- **Há níveis de acesso diferentes que devem ser respeitados?**
  - **Exemplo 1**: Sim, operadores não podem editar ou recusar exames, apenas médicos têm essa permissão dentro de sua unidade.
  - **Exemplo 2**: Sim, os administradores terão acesso a exames de todas as unidades, mas médicos e operadores só terão acesso à sua própria unidade.

- **Quais são os principais fluxos de autenticação e autorização?**
  - **Exemplo 1**: O operador se autentica no sistema e, ao criar um exame, o sistema valida se ele tem permissões para criar o exame na unidade vinculada ao seu `unidade_id`.
  - **Exemplo 2**: O médico se autentica e, ao acessar um exame, o sistema verifica se o exame pertence à sua unidade antes de permitir a edição ou laudo.

### 2.4. Cenários de Falha
- **O que acontece se uma API externa estiver indisponível?**
  - **Exemplo 1**: Se a API de validação de unidade estiver indisponível, o exame será marcado como "pendente de validação de unidade" até que a unidade possa ser confirmada.
  - **Exemplo 2**: Se o sistema externo de laudo estiver fora do ar, o médico receberá uma mensagem de erro e o sistema registrará que o laudo não pôde ser enviado.

- **Como o sistema deve reagir (timeout, retry, fallback)?**
  - **Exemplo 1**: No caso de timeout na verificação da unidade do operador, o sistema deve aplicar uma tentativa de retry e, caso não funcione, marcar o exame como "pendente" para revisão manual.
  - **Exemplo 2**: Para laudos, o sistema pode tentar reprocessar a ação com retry, e, em caso de falha, notificar o médico e registrar um log de erro.

- **Como tratamos dados inválidos enviados pelos usuários?**
  - **Exemplo 1**: Se o operador tentar criar um exame com uma unidade incorreta, o sistema deve bloquear a criação e exibir uma mensagem de erro.
  - **Exemplo 2**: Se o médico tentar laudar um exame de uma unidade diferente da sua, o sistema deve impedir a ação e registrar um erro no log de auditoria.

- **Precisamos fazer validações adicionais no backend?**
  - **Exemplo 1**: Sim, validar que o `unidade_id` do operador corresponde à unidade do exame durante a criação.
  - **Exemplo 2**: Sim, validar que o `unidade_id` do médico corresponde à unidade do exame durante o laudo ou edição.

- **Como o sistema lida com exceções não previstas?**
  - **Exemplo 1**: Exceções durante a criação de exames são registradas e notificações são enviadas ao operador para tentar novamente.
  - **Exemplo 2**: Se uma exceção ocorre durante o laudo, o sistema registra o erro e envia uma notificação ao médico para tentar laudar o exame posteriormente.

### 2.5. Desempenho e Escalabilidade
- **Qual é o impacto de performance esperado?**
  - **Exemplo 1**: O impacto esperado é mínimo, já que a validação de unidade pode ser feita no banco de dados com uma simples consulta de chave estrangeira.
  - **Exemplo 2**: O sistema de laudo pode ter uma carga adicional, mas a restrição por unidade não deve causar aumento significativo no tempo de resposta.

- **Como essa funcionalidade afetará o tempo de resposta do sistema?**
  - **Exemplo 1**: A validação da unidade no momento da criação do exame pode aumentar ligeiramente o tempo de resposta, mas será imperceptível para o usuário.
  - **Exemplo 2**: A verificação de unidade para médicos ao laudar exames não deve impactar o tempo de resposta de forma significativa.

- **Precisamos de estratégias de cache?**
  - **Exemplo 1**: Sim, pode ser interessante cachear a unidade do operador no frontend para reduzir a carga no backend durante a criação de múltiplos exames.
  - **Exemplo 2**: Sim, o cache da unidade dos médicos pode ajudar a melhorar a performance durante a busca e edição de exames.

- **Como garantir que o sistema escale com o aumento do número de usuários?**
  - **Exemplo 1**: Implementar consultas eficientes no banco de dados e realizar testes de carga para garantir que a validação por unidade não sobrecarregue o sistema com o aumento de operadores.
  - **Exemplo 2**: Para médicos, garantir que a validação por unidade seja otimizada e que as APIs externas para laudo estejam preparadas para escalabilidade.

---

## 3. Histórias de Sucesso e Fracasso

### 3.1. História de Sucesso
- **Como a funcionalidade funcionaria perfeitamente?**
  - **Exemplo 1**: O operador cria exames apenas na sua unidade, sem erros, e os exames são processados corretamente.
  - **Exemplo 2**: O médico consegue laudar e editar exames exclusivamente da sua unidade, garantindo conformidade com as regras de segurança.

- **Que resultados positivos os usuários experimentariam?**
  - **Exemplo 1**: Operadores criam exames de forma rápida e eficiente, com a certeza de que estão vinculados à unidade correta.
  - **Exemplo 2**: Médicos laudem exames com rapidez, sabendo que têm acesso apenas aos exames da sua unidade, garantindo segurança e privacidade.

### 3.2. História de Fracasso
- **Quais são os maiores riscos ou problemas que poderiam surgir?**
  - **Exemplo 1**: Exames são criados na unidade errada devido a falhas na validação da unidade do operador, gerando relatórios incorretos e inconsistências nos dados.
  - **Exemplo 2**: O médico consegue acessar ou editar exames de outras unidades por um erro de validação, comprometendo a segurança e privacidade dos dados dos pacientes.

- **O que deve ser considerado um fracasso (ex: tempo de resposta lento, dados incorretos)?**
  - **Exemplo 1**: Operadores conseguem criar exames em unidades erradas ou sem validação adequada, ou o tempo de resposta ao criar exames é muito lento, prejudicando a operação.
  - **Exemplo 2**: Médicos conseguem laudar exames de outras unidades ou a validação de unidade falha, permitindo edições indevidas, ou o processo de laudo demora muito, afetando a produtividade.

---

## 4. Técnica da Linha do Tempo

- **Como essa funcionalidade será usada no primeiro dia, após um mês e depois de 6 meses?**
  - **Exemplo 1**: No primeiro dia, os operadores começarão a criar exames exclusivamente em suas unidades, o que deve aumentar a precisão dos dados imediatamente. Após um mês, o sistema de relatórios começará a refletir essa melhoria na consistência dos dados. Em seis meses, o número de erros operacionais na criação de exames deve diminuir significativamente.
  - **Exemplo 2**: No primeiro dia, médicos terão a validação da unidade ao laudar exames. Após um mês, eles terão confiança de que estão operando apenas dentro de sua unidade. Em seis meses, o sistema estará plenamente integrado com registros auditáveis por unidade, com total conformidade às regras de privacidade e segurança.

- **Existe alguma mudança no comportamento esperado com o tempo?**
  - **Exemplo 1**: Com o tempo, espera-se que a criação de exames seja mais eficiente e confiável, com menos necessidade de intervenção manual para corrigir erros de unidade.
  - **Exemplo 2**: O sistema de laudo e edição deve se tornar mais estável e seguro, com médicos operando exclusivamente dentro de suas unidades, melhorando o controle sobre as permissões.

- **Precisamos fazer ajustes na persistência de dados ou logs para futuras auditorias?**
  - **Exemplo 1**: Sim, o sistema de logs deve registrar a unidade do operador ao criar exames, para garantir que auditorias futuras possam verificar se a criação foi feita na unidade correta.
  - **Exemplo 2**: Sim, o sistema de auditoria deve registrar toda ação de edição e laudo do médico, vinculando essas ações à unidade do exame e do médico, para garantir conformidade com as regras de segurança e auditoria.

---

## Resumo macro da história

- **Funcionalidade**: Sistema de gestão de exames médicos com restrição de acesso por unidade.
- **Usuário-alvo**: Operadores que criam exames e médicos que laudam, editam e recusam exames, ambos limitados à unidade onde estão registrados.
- **Migração necessária?** Sim, adicionar novas colunas às tabelas `exams` e `users` para armazenar o `unidade_id`, garantindo que todas as ações sejam rastreadas por unidade.
- **Regras de negócio**: Operadores podem criar exames apenas dentro de suas unidades, e médicos podem laudar, editar e recusar exames apenas da unidade onde estão vinculados.
- **Impacto**: O backend precisará tratar a validação de unidade tanto para a criação de exames quanto para o laudo, edição e recusa de exames, garantindo que nenhum operador ou médico possa realizar ações fora de sua unidade. Além disso, a auditoria e relatórios devem ser ajustados para garantir rastreabilidade por unidade.

---

