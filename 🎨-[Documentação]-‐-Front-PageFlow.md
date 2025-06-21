# 📜 Documentação do Frontend - **PageFlow**  

Este documento descreve a arquitetura, estrutura, funcionamento, padrões e alinhamento visual do frontend do **PageFlow**, desenvolvido em Next.js com TypeScript. A proposta central é permitir que usuários se cadastrem, façam login, acessem a página principal (Home) e possam criar novos posts, comentar nas publicações e acessar seus próprios perfis. Além disso, há uma área dedicada a categorias, permitindo a filtragem dos posts de acordo com temas específicos.

---  
<br>

## 🏗️ 1. Estrutura Geral do Frontend  

O frontend segue uma arquitetura modular, organizada para garantir escalabilidade, facilidade de manutenção e aderência às boas práticas de desenvolvimento.  

### 🔍 Estrutura de Pastas  

![image](https://github.com/user-attachments/assets/11f12f7c-570c-4a65-834d-e10254f9425e)

---  
<br>

## 🚀 2. Tecnologias e Bibliotecas Utilizadas  

| Tecnologia        | Descrição                                                           |
|-------------------|---------------------------------------------------------------------|
| **Next.js**       | Framework React com suporte a SSR, SSG e roteamento otimizado.     |
| **React**         | Biblioteca para construção de interfaces.                          |
| **TypeScript**    | Superset do JavaScript com tipagem estática para maior segurança.  |
| **Tailwind CSS**  | Framework utilitário para estilização rápida e responsiva.         |
| **styled-components** | CSS-in-JS para componentes com estilização modular.            |
| **ESLint + Prettier** | Ferramentas de lint e formatação para padronizar o código.      |
| **JWT**           | Autenticação baseada em token para persistência de sessões.         |
| **Fetch API**     | Comunicação com backend via requisições HTTP.                      |  

### ⭐ Vantagens  
- **Next.js** - é um SEO amigável, que apresenta ótimo desempenho, roteamento simplificado e renderização híbrida.  
- **Tailwind** - Permite a agilidade na construção de layouts e responsividade nativa.  
- **styled-components** - Oferece estilo encapsulado, reaproveitamento e facilidade na manutenção.  
- **TypeScript** - Possibilita a redução de erros e melhoria na qualidade do código.  
- **Padronização** - ESLint + Prettier garantem código consistente e legível.  

---  
<br>

## 🗺️ 3. Descrição das Páginas  

| Página             | Descrição                                                                                           |
|--------------------|-----------------------------------------------------------------------------------------------------|
| **Login**         | Tela de autenticação. Onde o usuário realiza o login em sua conta cadastrada para realizar o uso da interface.                    |
| **Cadastro**      | Tela de cadastro de novos usuários com formulário de entrada.                                       |
| **Home**        | Página principal com feed de posts, barra de categorias e navegação geral.                  |                            |
| **Categoria**    | Lista as categorias principais do blog, agrupando os posts nelas, facilitando a navegação temática.                          |
| **Usuário**          | Página do perfil do usuário. Exibe seus dados, posts cadastrados e rascunhos.     |  


---  
<br>

## 🎨 4. Alinhamento com a Identidade Visual  

O frontend foi desenvolvido para refletir fielmente a identidade visual proposta, garantindo consistência, acessibilidade e modernidade. Contudo, ainda há funcionalidade que não foram implementadas conforme a proposta de identidade visual devido tempo de desenvolvimento.

### 🎯 Aplicação da Paleta de Cores  
- **Primária** - Claret (`#9C0D38`) — Aplicada em headers, botões principais e destaques. 
Essa foi a cor selecionada como marca do PageFlow e aplicada em conceitos específicos para promover destaque, conforme o estipulado.
 
- **Secundárias:**  
  - Alabaster (`#F1F0E9`) — Fundos suaves.  
  - Space Cadet (`#2F2E41`) — Fundos escuros, cards e seções de conteúdo.  
  - Platinum (`#E9E9E9`) — Campos de formulário e elementos neutros.  
  - Rosy Brown (`#C79CA9`) — Botões secundários, detalhes visuais.  
  - White (`#FFFFFF`) — Texto e fundos principais.  
  - Black (`#000000`) — Textos, ícones e elementos de contraste.  

<br>

### 🔡 Tipografia  
- **Lora** - Títulos, logotipo e headers.  
- **Poppins** - Textos corridos, descrições e conteúdos.  

<br>

### 🖌️ Layout e Hierarquia Visual  
Ao longo de toda a contrução do layout, foi feito uso consistente de espaçamentos e grid responsivo. Além disso, houve um cuidado com contrastes garantindo assim a acessibilidade. E, foi feito o uso de componentes seguindo a identidade de cores, tipografia e iconografia definida no Figma.  
Abaixo conseguimos ver a aplicação de todos os conceitos e definições no site de fato desenvolvido.

![image](https://github.com/user-attachments/assets/50a4687c-e91a-45cc-92f8-ac4baf6b24d6)
  <sub>(exemplo visual - Página Cadastro)</sub>

![image](https://github.com/user-attachments/assets/ee9809cf-449e-40f8-ad8b-5a7ea0048e8b)
  <sub>(exemplo visual - Página Login)</sub>

![image](https://github.com/user-attachments/assets/1bf6994c-b1c2-4cc8-a34c-a5762520435f)
  <sub>(exemplo visual - Página Home)</sub>

![image](https://github.com/user-attachments/assets/ca285532-63a6-4dea-b6fe-f82f2d641bee)
  <sub>(exemplo visual - Página de Categorias)</sub>

![image](https://github.com/user-attachments/assets/7b27bc8d-f0ac-483a-af3b-02d654ca539f)
  <sub>(exemplo visual - Página de Categorias abrindo pelo agrupamento da categoria "Uncategorized")</sub>

![image](https://github.com/user-attachments/assets/dbfd9bb6-1ca8-4ae8-a442-79169db897e7)
  <sub>(exemplo visual - Página de Usuário)</sub>

---  
<br>

## 🧠 5. Padrões de Código, Organização e Componentes  

### 🏗️ Componentização  

### 🔥 Boas Práticas Adotadas  
- **Componentização** - Cada parte da interface é separada em componentes isolados e reaproveitáveis.  
- **Tipagem Estrita** - Uso de TypeScript em todo o projeto para reduzir erros e melhorar o desenvolvimento colaborativo.  
- **Estilização Híbrida** - Tailwind para estrutura base e styled-components para componentes com regras visuais específicas.  
- **Padronização** - Ferramentas como ESLint e Prettier garantem qualidade, organização e consistência do código.  
- **Responsividade** - Layout mobile-first garantido via Tailwind.

![image](https://github.com/user-attachments/assets/f9c28297-9932-4152-9300-ebdb922f58bd)
  <sub>(exemplo visual - Home Page (page.tsx))</sub>

### 📜 Convenções de Código  
- **Padrões de Nomenclatura:**  
Durante todo o código foi adotada a consistência nos nomes de arquivos, funções variáveis e componentes para garantir legibilidade e manutenção do projeto.

- **Arquivos:**  
Cada componente fica dentro de sua própria pasta, assim a estrutura robusta apresenta uma organização clara e intuitiva onde cada pasta armazena os estilos próprios, a lógica e a tipagem específica.

- **Organização** - Cada componente possui sua própria pasta, contendo:  
  - `index.tsx` — Código do componente.  
  - `styles.ts` — Estilização específica.  
  - `types.ts` — Tipagem específica (quando aplicável). 

![image](https://github.com/user-attachments/assets/f990ed3d-fe85-4a28-a181-97d1b5ff01e4)

<br>

## 🧠 6. APIs e Integração com o Backend 

O projeto foi estruturado para ter uma camada dedicada à integração com o backend, localizada na pasta API. Nessa pasta, cada funcionalidade relacionada à comunicação com o servidor está organizada em arquivos separados, facilitando a manutenção e a escalabilidade.

### 📜 Organização das APIs

- **PostCategorias.tsx** -  Responsável por buscar e gerenciar as categorias de posts disponíveis no blog
- **Comments, DeletePost, GetPosts, Posts, PutPost, UserAPI, WritePost** - Cada uma dessas pastas e arquivos cuida de uma operação específica, como comentários, exclusão de posts, busca de posts, criação, atualização, manipulação de dados do usuário e escrita de novos posts.

![image](https://github.com/user-attachments/assets/ad96da2d-3f2e-4c8c-83b4-7bdbcd595b73)

![image](https://github.com/user-attachments/assets/3eb47ff1-aeb8-47b2-b224-eda4e25455e8)
  <sub>(exemplo visual - GetComents.tsx)</sub>

Essa separação permite que o código fique mais limpo, modular e fácil de entender, seguindo o princípio de responsabilidade única.

### 📜 Pontos de destaque dessa implementação

- **Segurança** - A chamada à API exige um token de autenticação, garantindo que apenas usuários autenticados possam acessar as categorias.
- **Tratamento de erros** - O código trata possíveis falhas de conexão ou autenticação, retornando um array vazio e exibindo mensagens de erro claras.
- **Boas práticas de tipagem** - O uso de interface garante que os dados recebidos da API estejam no formato esperado.
- **Isolamento de responsabilidade** - Cada função lida com uma operação específica, facilitando testes e futuras modificações.

<br>
<br>

## ✅ Conclusão  

O frontend do **PageFlow** foi construído para oferecer uma navegação fluida, intuitiva e alinhada com a proposta estética e funcional do projeto. O uso de tecnologias modernas garante uma base sólida, fácil de escalar, performática e com ótima experiência para o usuário.  

Essa documentação permite que novos desenvolvedores compreendam rapidamente o funcionamento do projeto, suas responsabilidades e mantenham o alto padrão visual e técnico da aplicação.  

---

