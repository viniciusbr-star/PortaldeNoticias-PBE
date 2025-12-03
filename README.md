
<div align="center">

# 📰 Portal de Notícias Dinâmico

![NodeJS](https://img.shields.io/badge/node.js-6DA55F?style=for-the-badge&logo=node.js&logoColor=white)
![Express.js](https://img.shields.io/badge/express.js-%23404d59.svg?style=for-the-badge&logo=express&logoColor=%2361DAFB)
![EJS](https://img.shields.io/badge/EJS-B4CA65?style=for-the-badge&logo=ejs&logoColor=white)
![CSS3](https://img.shields.io/badge/css3-%231572B6.svg?style=for-the-badge&logo=css3&logoColor=white)

<br>

**Um agregador de notícias em tempo real desenvolvido na UC: Programação Back-End.**

[Sobre](#-sobre-o-projeto) • [Funcionalidades](#-funcionalidades) • [Como Rodar](#-como-rodar-este-projeto)

</div>

---

## 💻 Sobre o Projeto

Este projeto é um portal de notícias que se atualiza automaticamente. Ele conecta o backend a uma API externa (**NewsAPI**) para buscar manchetes do momento diretamente da internet.

Diferente de um site estático, aqui o conteúdo nunca fica velho:
> *Quando o site carrega, ele puxa as notícias mais recentes do Brasil, exibindo foto, título e descrição de cada uma em tempo real.*


---

## 🚀 Funcionalidades

- [x] **Conexão com API:** Consumo de dados reais via NewsAPI.
- [x] **Renderização Dinâmica:** Uso de EJS para criar o HTML automaticamente.
- [x] **Tratamento de Erros:** O site não quebra se a API falhar (exibe imagens padrão).
- [x] **Busca:** Barra de pesquisa por assuntos.

---

## 🛠️ Como Rodar este projeto

Siga o passo a passo abaixo para executar o servidor no seu computador:

### 1. Instalação
Abra o terminal na pasta do projeto e instale as dependências:
```bash
npm install 
``` 

### 2. Configuração de Segurança
Crie um arquivo chamado .env na raiz do projeto (fora da pasta public) com o seguinte conteúdo:
```bash
API_KEY=SUA_CHAVE_DA_NEWSAPI
PORT=3000
```

### 3. Execute o Servidor
No terminal, inicie a aplicação com o comando:
```bash
node app.js
``` 

---

<div align="center">

  <br>

  ###  ✍🏻 Feito  por ✍🏻

  **Vinicius de Oliveira Silva**


  <a href="https://www.linkedin.com/in/vin%C3%ADcius-de-oliveira-silva-33586235b/" target="_blank">
    <img src="https://img.shields.io/badge/-LinkedIn-%230077B5?style=for-the-badge&logo=linkedin&logoColor=white" target="_blank">
  </a> 
  <a href="https://github.com/viniciusbr-star" target="_blank">
    <img src="https://img.shields.io/badge/-GitHub-%23181717?style=for-the-badge&logo=github&logoColor=white" target="_blank">
  </a>
  <a href="mailto:vinicius.o.silva15@aluno.senai.br" target="_blank">
    <img src="https://img.shields.io/badge/-Gmail-%23D14836?style=for-the-badge&logo=gmail&logoColor=white" target="_blank">
  </a>

</div>