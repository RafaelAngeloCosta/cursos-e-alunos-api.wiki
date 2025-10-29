💾 RNF01 - Persistência em Memória

Descrição: O sistema deve armazenar todos os dados (alunos, funcionários, cursos, matrículas) exclusivamente em memória durante a execução da aplicação, sem uso de banco de dados externo ou arquivos.
Critério: Todos os dados são perdidos ao reiniciar a aplicação.
Justificativa: Facilitar testes, prototipação e garantir agilidade no desenvolvimento.

🔐 RNF02 - Autenticação Segura com JWT

Descrição: O sistema deve utilizar autenticação baseada em token JWT para proteger todos os endpoints sensíveis, diferenciando permissões de aluno e funcionário.
Critério: Endpoints protegidos exigem token JWT válido no header Authorization, e o sistema deve validar o perfil do usuário para cada operação.
Justificativa: Garantir segurança, controle de acesso e segregação de funções.

📘 RNF03 - Documentação Interativa com Swagger

Descrição: O sistema deve disponibilizar documentação completa, interativa e atualizada dos endpoints via Swagger, incluindo exemplos de requisição e resposta, status code e modelos de dados.
Critério: A documentação deve estar acessível no endpoint /docs e refletir fielmente a implementação da API.
Justificativa: Facilitar o uso, integração e manutenção da API por desenvolvedores.

🧱 RNF04 - Estrutura Modular e em Camadas

Descrição: O sistema deve ser organizado em camadas separadas de rotas, controladores, serviços e modelos, promovendo modularidade e separação de responsabilidades.
Critério: Cada camada deve conter apenas a lógica correspondente, facilitando manutenção e evolução do código.
Justificativa: Melhor organização, escalabilidade e clareza do projeto.

⚡ RNF05 - Tempo de Resposta

Descrição: O sistema deve responder a qualquer requisição em até 2 segundos, considerando o contexto de uso em memória.
Critério: Operações de cadastro, consulta, matrícula e autenticação devem ser processadas rapidamente.
Justificativa: Garantir boa experiência de uso e agilidade nas operações.

✅ RNF06 - Validação de Dados

Descrição: O sistema deve validar todos os dados recebidos nas requisições, garantindo que os campos obrigatórios estejam presentes e corretos.
Critério: Rejeitar requisições com dados ausentes ou inválidos, retornando mensagens de erro apropriadas.
Justificativa: Garantir integridade e confiabilidade das informações.