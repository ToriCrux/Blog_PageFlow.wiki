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
- **Next.js** - SEO amigável, ótimo desempenho, roteamento simplificado e renderização híbrida.  
- **Tailwind** - Agilidade na construção de layouts e responsividade nativa.  
- **styled-components** - Estilo encapsulado, reaproveitamento e facilidade na manutenção.  
- **TypeScript** - Redução de erros e melhoria na qualidade do código.  
- **Padronização** - ESLint + Prettier garantem código consistente e legível.  

---  
<br>

## 🗺️ 3. Descrição das Páginas  

| Página             | Descrição                                                                                           |
|--------------------|-----------------------------------------------------------------------------------------------------|
| **/login**         | Tela de autenticação. Inclui formulário de login e botão para login via Google.                    |
| **/register**      | Tela de cadastro de novos usuários com formulário de entrada.                                       |
| **/** (Home)       | Página principal com feed de posts, barra de categorias, busca e navegação geral.                  |
| **/search**        | Tela de exibição dos resultados de busca filtrados por palavras-chave.                             |
| **/categories**    | Lista os posts agrupados por categoria, facilitando a navegação temática.                          |
| **/user**          | Página do perfil do usuário. Exibe seus dados, posts cadastrados e funcionalidades específicas.     |  


---  
<br>

## 🎨 4. Alinhamento com a Identidade Visual  

O frontend foi desenvolvido para refletir fielmente a identidade visual proposta, garantindo consistência, acessibilidade e modernidade.  

### 🎯 Aplicação da Paleta de Cores  
- **Primária** - Claret (`#9C0D38`) — Aplicada em headers, botões principais e destaques.
 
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
- Uso consistente de espaçamentos e grid responsivo.  
- Contraste garantido para acessibilidade.  
- Componentes seguem a identidade de cores, tipografia e iconografia definida no Figma.  

📌 **Sugestão:** Inserir prints de telas como Login, Home e User para demonstrar aderência visual.  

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

### 📜 Convenções de Código  
- **Nomenclatura:**  
  - Componentes - `PascalCase`  
  - Funções e variáveis - `camelCase`  

- **Arquivos:**  
  - Componentes com extensão `.tsx`  
  - Estilos globais no diretório `/styles`  
  - Tipos globais em `/types`  

- **Organização** - Cada componente possui sua própria pasta quando necessário, contendo:  
  - `index.tsx` — Código do componente.  
  - `styles.ts` — Estilização específica.  
  - `types.ts` — Tipagem específica (quando aplicável).  


![image](https://github.com/user-attachments/assets/4ce7b90b-7636-4245-98ef-4327ba96cd0a)
  _<sub>(exemplo visual - Home Page (page.tsx)</sub>

<br>
---  
<br>

## ✅ Conclusão  

O frontend do **Page Flow** foi construído para oferecer uma navegação fluida, intuitiva e alinhada com a proposta estética e funcional do projeto. O uso de tecnologias modernas garante uma base sólida, fácil de escalar, performática e com ótima experiência para o usuário.  

Essa documentação permite que novos desenvolvedores compreendam rapidamente o funcionamento do projeto, suas responsabilidades e mantenham o alto padrão visual e técnico da aplicação.  

---

