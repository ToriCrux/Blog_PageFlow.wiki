# 📜 Documentação da Arquitetura do **Page Flow**  

Este documento descreve a arquitetura do sistema **Page Flow**, detalhando cada camada e os componentes envolvidos no fluxo de dados e processamento.  

---

## 🏗️ **Visão Geral**  

A arquitetura do **Page Flow** é dividida em cinco camadas principais:  

1. **Frontend** – Responsável pela interface do usuário e interação com o sistema.  
2. **Apresentação** – Gerencia as requisições do frontend e encaminha para a camada de negócio.  
3. **Lógica de Negócio** – Contém as regras do sistema e decide como os dados são processados.  
4. **Serviços de Terceiros** – Serviços externos utilizados, como cache e autenticação.  
5. **Dados** – Responsável pelo armazenamento persistente das informações.  

Cada uma dessas camadas tem uma função específica no funcionamento da aplicação.

![image](https://github.com/user-attachments/assets/84229f6f-8d36-40cf-9c13-300f3e3b057d)


---

## 🎨 **1. Frontend**  

### **1.1 Web (Next.js)**  
O frontend da aplicação é desenvolvido utilizando **Next.js**, um framework React que permite renderização no lado do servidor (SSR) e melhora o desempenho da aplicação.  

- Responsável por exibir a interface do usuário e capturar interações.  
- Envia requisições para o backend via API.  
- Recebe respostas e renderiza as informações na interface.  

---

## 🎯 **2. Apresentação**  

### **2.1 Controller**  
O *Controller* atua como intermediário entre o frontend e a camada de lógica de negócio.  

- Recebe requisições do Next.js.  
- Encaminha os dados para a camada de serviços.  
- Retorna as respostas processadas ao frontend.  

---

## 🧠 **3. Lógica de Negócio**  

### **3.1 Services**  
Os *Services* contêm as regras de negócio da aplicação e gerenciam a lógica principal do sistema.  

- Decidem se os dados devem ser recuperados do cache (Redis) ou do banco de dados principal (PostgreSQL).  
- Encaminham informações para a camada de repositório.  
- Realizam validações e processamentos necessários antes de enviar dados ao frontend.  

### **3.2 Cache**  
Antes de acessar o banco de dados, a aplicação verifica se a informação já está armazenada no **Redis** para otimizar a performance.  

- Se a informação estiver no cache (*Sim*), os dados são recuperados diretamente do Redis.  
- Caso contrário (*Não*), os dados são buscados no PostgreSQL e posteriormente armazenados no cache para futuras requisições.  

### **3.3 Repository (Redis e PostgreSQL)**  
A camada de repositório é responsável por acessar os bancos de dados.  

- **Repository (Redis)**: Acessa o cache para buscar informações rapidamente.  
- **Repository (PostgreSQL)**: Consulta o banco de dados principal caso os dados não estejam disponíveis no cache.  

### **3.4 Model**  
Os *Models* representam as entidades do sistema e garantem que os dados manipulados sigam a estrutura esperada.  

---

## 🌍 **4. Serviços de Terceiros**  

### **4.1 Redis**  
O Redis é utilizado como mecanismo de cache para melhorar a velocidade das requisições.  

- Evita acessos desnecessários ao banco de dados principal.  
- Armazena informações temporárias para recuperação rápida.  

### **4.2 OAuth Google**  
A aplicação permite autenticação via **OAuth Google**, garantindo um login seguro e simplificado.  

- O usuário pode se autenticar com sua conta Google.  
- O token de autenticação gerado pode ser utilizado para acessar recursos do sistema.  

---

## 🗄️ **5. Dados**  

### **5.1 PostgreSQL**  
O PostgreSQL é o banco de dados principal do *Page Flow*, responsável pelo armazenamento persistente das informações.  

- Armazena todas as postagens, comentários e informações de usuários.  
- Garante integridade e segurança dos dados.  
- Suporta consultas complexas para fornecer dados ao frontend.  

---

## 🔄 **Fluxo de Funcionamento**  

1️⃣ O usuário interage com a interface no **Next.js**, enviando requisições para o backend.  
2️⃣ O **Controller** recebe a requisição e encaminha para a camada de **Serviços**.  
3️⃣ Os **Services** verificam se os dados estão armazenados no cache (**Redis**).  
   - Se os dados estão no Redis, são retornados diretamente.  
   - Se não estão, são buscados no **PostgreSQL** e armazenados no cache para futuras requisições.  
4️⃣ Os dados processados são retornados ao frontend para exibição ao usuário.  
5️⃣ Caso seja um login, o usuário pode autenticar-se via **OAuth Google** antes de acessar recursos do sistema.  

---

## ✅ **Conclusão**  

A arquitetura do **Page Flow** foi projetada para ser escalável, performática e organizada. O uso de cache (**Redis**), autenticação segura (**OAuth Google**) e um banco de dados robusto (**PostgreSQL**) garante eficiência no processamento e armazenamento dos dados.  

Essa separação em camadas melhora a manutenibilidade e permite que o sistema cresça de forma estruturada. 🚀  

