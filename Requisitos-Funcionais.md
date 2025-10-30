# 📖 Requisitos Funcionais

---

## 🧑‍💼 RF01 - Registro de Funcionário

**Descrição:**  
Permitir o cadastro de funcionários informando nome, email e senha.  
Funcionários podem acessar todas as funcionalidades do sistema após login.  

**Justificativa:**  
Controle de acesso administrativo e gerenciamento do sistema.

---

## 🎓 RF02 - Registro de Aluno

**Descrição:**  
Permitir o cadastro de alunos informando nome, email e senha.  
Alunos podem consultar apenas os cursos em que estão matriculados após login.  

**Justificativa:**  
Controle de acesso individualizado para alunos.

---

## 📚 RF03 - Registro de Curso

**Descrição:**  
Permitir o cadastro de cursos informando nome, descrição, tempo de duração e status (ativo/inativo).  

**Justificativa:**  
Gerenciar a oferta de cursos disponíveis para matrícula.

---

## 🚦 RF04 - Ativação e Desativação de Curso

**Descrição:**  
Funcionário pode ativar ou desativar um curso.  
Cursos ativos são apresentados na lista de cursos disponíveis para alunos.  

⚠️ **Regra:** Não é permitido desativar um curso que esteja vinculado a algum aluno.  

**Justificativa:**  
Garantir que apenas cursos disponíveis e sem alunos vinculados possam ser desativados.

---

## 📝 RF05 - Registro de Matrícula

**Descrição:**  
Permitir que um funcionário realize a matrícula de um aluno em um curso.  

🚫 **Regra:** Não é permitido matricular o mesmo aluno mais de uma vez no mesmo curso.  

**Justificativa:**  
Evitar duplicidade de matrículas e garantir integridade dos dados.

---

## 🔍 RF06 - Consulta de Cursos e Alunos

**Descrição:**  
Permitir a busca de alunos, busca de cursos e busca de alunos e seus cursos.  

👨‍🎓 **Alunos:** Podem consultar apenas os cursos em que estão matriculados.  
🧑‍💼 **Funcionários:** Podem consultar todas as informações.  

**Justificativa:**  
Garantir acesso restrito e seguro às informações conforme o perfil do usuário.

---
