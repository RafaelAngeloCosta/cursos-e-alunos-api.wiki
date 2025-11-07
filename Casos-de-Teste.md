# 🧾 Casos de Teste (Baseados na ISO-29119-3)

---

### 🧩 CT01/1 — Cadastro de Funcionário com Dados Válidos
**Objetivo:** Verificar se é possível cadastrar um novo funcionário com nome, email e senha válidos.  
**Prioridade:** Alta  
**Rastreabilidade:** RF01  
**Pré-Condições:** Nenhum funcionário cadastrado com o mesmo nome/email.  

| Passos | Ação | Resultados Esperados |
|--------|------|----------------------|
| Passo 1 | Enviar requisição **POST** para `/funcionarios/registrar` com nome, email e senha válidos | Funcionário cadastrado com sucesso (**status 201**) |

**Pós-Condições:** Funcionário cadastrado disponível para login.

---

### 🧩 CT01/2 — Cadastro de Funcionário com Nome/Email Duplicado
**Objetivo:** Verificar se o sistema impede cadastro de funcionário com nome ou email já existente.  
**Prioridade:** Alta  
**Rastreabilidade:** RF01  
**Pré-Condições:** Funcionário já cadastrado com o mesmo nome/email.  

| Passos | Ação | Resultados Esperados |
|--------|------|----------------------|
| Passo 1 | Enviar requisição **POST** para `/funcionarios/registrar` com nome/email já cadastrado | Retorno de erro informando que o funcionário já existe (**status 400**) |

**Pós-Condições:** Nenhum novo funcionário cadastrado.

---

### 🧩 CT02/1 — Login de Funcionário com Credenciais Válidas
**Objetivo:** Verificar se o funcionário consegue realizar login com nome e senha corretos.  
**Prioridade:** Alta  
**Rastreabilidade:** RF01  
**Pré-Condições:** Funcionário cadastrado.  

| Passos | Ação | Resultados Esperados |
|--------|------|----------------------|
| Passo 1 | Enviar requisição **POST** para `/funcionarios/login` com nome e senha corretos | Retorno de token JWT (**status 200**) |

**Pós-Condições:** Token JWT disponível para uso nos endpoints protegidos.

---

### 🧩 CT02/2 — Login de Funcionário com Senha Incorreta
**Objetivo:** Verificar se o sistema impede login com senha incorreta.  
**Prioridade:** Alta  
**Rastreabilidade:** RF01  
**Pré-Condições:** Funcionário cadastrado.  

| Passos | Ação | Resultados Esperados |
|--------|------|----------------------|
| Passo 1 | Enviar requisição **POST** para `/funcionarios/login` com senha incorreta | Retorno de erro de credenciais inválidas (**status 401**) |

**Pós-Condições:** Login não realizado, sem token JWT gerado.

---

### 🧩 CT03/1 — Cadastro de Aluno com Dados Válidos
**Objetivo:** Verificar se é possível cadastrar um novo aluno com nome, email e senha válidos.  
**Prioridade:** Alta  
**Rastreabilidade:** RF02  
**Pré-Condições:** Nenhum aluno cadastrado com o mesmo nome/email.  

| Passos | Ação | Resultados Esperados |
|--------|------|----------------------|
| Passo 1 | Enviar requisição **POST** para `/alunos/registrar` com nome, email e senha válidos | Aluno cadastrado com sucesso (**status 201**) |

**Pós-Condições:** Aluno cadastrado disponível para login.

---

### 🧩 CT03/2 — Cadastro de Aluno com Nome/Email Duplicado
**Objetivo:** Verificar se o sistema impede cadastro de aluno com nome ou email já existente.  
**Prioridade:** Alta  
**Rastreabilidade:** RF02  
**Pré-Condições:** Aluno já cadastrado com o mesmo nome/email.  

| Passos | Ação | Resultados Esperados |
|--------|------|----------------------|
| Passo 1 | Enviar requisição **POST** para `/alunos/registrar` com nome/email já cadastrado | Retorno de erro informando que o aluno já existe (**status 400**) |

**Pós-Condições:** Nenhum novo aluno cadastrado.

---

### 🧩 CT04/1 — Login de Aluno com Credenciais Válidas
**Objetivo:** Verificar se o aluno consegue realizar login com nome e senha corretos.  
**Prioridade:** Alta  
**Rastreabilidade:** RF02  
**Pré-Condições:** Aluno cadastrado.  

| Passos | Ação | Resultados Esperados |
|--------|------|----------------------|
| Passo 1 | Enviar requisição **POST** para `/alunos/login` com nome e senha corretos | Retorno de token JWT (**status 200**) |

**Pós-Condições:** Token JWT disponível para uso nos endpoints protegidos.

---

### 🧩 CT04/2 — Login de Aluno com Senha Incorreta
**Objetivo:** Verificar se o sistema impede login de aluno com senha incorreta.  
**Prioridade:** Alta  
**Rastreabilidade:** RF02  
**Pré-Condições:** Aluno cadastrado.  

| Passos | Ação | Resultados Esperados |
|--------|------|----------------------|
| Passo 1 | Enviar requisição **POST** para `/alunos/login` com senha incorreta | Retorno de erro de credenciais inválidas (**status 401**) |

**Pós-Condições:** Login não realizado, sem token JWT gerado.

---

### 🧩 CT05/1 — Cadastro de Curso com Dados Válidos
**Objetivo:** Verificar se é possível cadastrar um novo curso com nome, descrição, tempo e status de ativo.  
**Prioridade:** Alta  
**Rastreabilidade:** RF03  
**Pré-Condições:** Funcionário autenticado (token JWT válido).  

| Passos | Ação | Resultados Esperados |
|--------|------|----------------------|
| Passo 1 | Enviar requisição **POST** para `/cursos` com dados válidos | Curso cadastrado com sucesso (**status 201**) |

**Pós-Condições:** Curso cadastrado disponível para matrícula.

---

### 🧩 CT05/2 — Cadastro de Curso com Nome Duplicado
**Objetivo:** Verificar se o sistema impede cadastro de curso com nome já existente.  
**Prioridade:** Alta  
**Rastreabilidade:** RF03  
**Pré-Condições:** Funcionário autenticado, curso já cadastrado com o mesmo nome.  

| Passos | Ação | Resultados Esperados |
|--------|------|----------------------|
| Passo 1 | Enviar requisição **POST** para `/cursos` com nome já cadastrado | Retorno de erro informando que o curso já existe (**status 400**) |

**Pós-Condições:** Nenhum novo curso cadastrado.

---

### 🧩 CT06/1 — Desativação de Curso sem Alunos Matriculados
**Objetivo:** Verificar se é possível desativar um curso sem alunos matriculados.  
**Prioridade:** Alta  
**Rastreabilidade:** RF04  
**Pré-Condições:** Funcionário autenticado, curso cadastrado sem alunos matriculados.  

| Passos | Ação | Resultados Esperados |
|--------|------|----------------------|
| Passo 1 | Enviar **PATCH** para `/cursos/{id}/desativar` | Curso desativado com sucesso (**status 200**) |

**Pós-Condições:** Curso desativado e não disponível para matrícula.

---

### 🧩 CT06/2 — Desativação de Curso com Alunos Matriculados
**Objetivo:** Verificar se o sistema impede desativação de curso com alunos matriculados.  
**Prioridade:** Alta  
**Rastreabilidade:** RF04  
**Pré-Condições:** Funcionário autenticado, curso cadastrado com pelo menos um aluno matriculado.  

| Passos | Ação | Resultados Esperados |
|--------|------|----------------------|
| Passo 1 | Enviar **PATCH** para `/cursos/{id}/desativar` | Retorno de erro informando que o curso está vinculado a aluno (**status 400**) |

**Pós-Condições:** Curso permanece ativo.

---

### 🧩 CT07/1 — Matrícula de Aluno em Curso
**Objetivo:** Verificar se é possível matricular um aluno em um curso.  
**Prioridade:** Alta  
**Rastreabilidade:** RF05  
**Pré-Condições:** Funcionário autenticado, aluno e curso cadastrados.  

| Passos | Ação | Resultados Esperados |
|--------|------|----------------------|
| Passo 1 | Enviar **POST** para `/matriculas` com `alunoId` e `cursoId` válidos | Matrícula realizada com sucesso (**status 201**) |

**Pós-Condições:** Aluno matriculado no curso.

---

### 🧩 CT07/2 — Matrícula Duplicada de Aluno em Curso
**Objetivo:** Verificar se o sistema impede matrícula duplicada de aluno no mesmo curso.  
**Prioridade:** Alta  
**Rastreabilidade:** RF05  
**Pré-Condições:** Funcionário autenticado, aluno já matriculado no curso.  

| Passos | Ação | Resultados Esperados |
|--------|------|----------------------|
| Passo 1 | Enviar **POST** para `/matriculas` com os mesmos `alunoId` e `cursoId` | Retorno de erro informando que o aluno já está matriculado (**status 400**) |

**Pós-Condições:** Aluno permanece matriculado apenas uma vez no curso.

---

### 🧩 CT08/1 — Consulta de Cursos e Alunos por Funcionário
**Objetivo:** Verificar se o funcionário consegue consultar todos os cursos e alunos cadastrados.  
**Prioridade:** Média  
**Rastreabilidade:** RF06  
**Pré-Condições:** Funcionário autenticado, dados cadastrados.  

| Passos | Ação | Resultados Esperados |
|--------|------|----------------------|
| Passo 1 | Funcionário envia **GET** para `/cursos` e `/alunos` | Retorno de erro informando Acesso negado (**status 403**) |

**Pós-Condições:** Funcionário não visualiza os cursos que o aluno está matriculado.

---

### 🧩 CT08/2 — Consulta de Cursos Matriculados por Aluno
**Objetivo:** Verificar se o aluno consegue consultar apenas os cursos em que está matriculado.  
**Prioridade:** Média  
**Rastreabilidade:** RF06  
**Pré-Condições:** Aluno autenticado, dados cadastrados.  

| Passos | Ação | Resultados Esperados |
|--------|------|----------------------|
| Passo 1 | Aluno envia **GET** para `/alunos/meus-cursos` | Retorno apenas dos cursos em que está matriculado |

**Pós-Condições:** Aluno visualiza apenas seus cursos matriculados.
