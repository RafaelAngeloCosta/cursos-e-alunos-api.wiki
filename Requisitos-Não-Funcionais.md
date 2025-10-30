# 🧩 Requisitos Não Funcionais

---

## ⚙️ RNF01 - Eficiência de Performance

**Descrição:**  
Testar se todas as operações da API (cadastro, consulta, matrícula, autenticação) respondem em até **2 segundos**, mesmo sob carga moderada de requisições simultâneas.

---

## 🔗 RNF02 - Compatibilidade

**Descrição:**  
Testar o funcionamento da API em diferentes ambientes de execução **Node.js**.  
Validar a compatibilidade com diferentes ferramentas de consumo de API, como **Postman**, **Swagger UI** e **curl**.

---

## 🧭 RNF03 - Usabilidade

**Descrição:**  
Verificar se a documentação **Swagger** está clara, completa e permite fácil entendimento e uso dos endpoints por desenvolvedores.  
Validar se as mensagens de erro retornadas pela API são compreensíveis e orientam o usuário para a correção adequada.

---

## 🔁 RNF04 - Confiabilidade

**Descrição:**  
Realizar testes de repetição de operações (ex: múltiplos cadastros, consultas e matrículas) para garantir que o sistema não apresente falhas ou comportamentos inesperados.  
Testar a **tolerância a falhas**, simulando requisições inválidas e verificando se a API responde adequadamente sem comprometer o funcionamento.

---

## 🔒 RNF05 - Segurança

**Descrição:**  
Testar se endpoints protegidos rejeitam requisições sem **token JWT** ou com token inválido.  
Verificar se as **permissões de acesso** (aluno x funcionário) são respeitadas em todos os endpoints protegidos.

---

## 🧩 RNF06 - Manutenibilidade

**Descrição:**  
Validar se a separação em camadas (**rotas**, **controladores**, **serviços** e **modelos**) permite fácil alteração e correção de funcionalidades sem impacto em outras partes do sistema.

---

## 💻 RNF07 - Portabilidade

**Descrição:**  
Testar a instalação e execução da API em diferentes sistemas operacionais (**Windows**, **Linux**) e versões do **Node.js** suportadas.

---

## 🎯 RNF08 - Eficácia

**Descrição:**  
Verificar se os usuários (**aluno** e **funcionário**) conseguem atingir seus objetivos — **cadastro**, **login**, **matrícula** e **consulta** — de forma completa e correta, conforme as regras de negócio implementadas.

---
