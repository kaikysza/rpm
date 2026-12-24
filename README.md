<div align="center">

<img src="projeto-main/src/imagens/logo.png" alt="RPM Wear" width="140" />

# RPM Wear — Gestão de Loja

**Sistema web de vendas, estoque e gestão para a loja de roupas RPM Wear**

![PHP](https://img.shields.io/badge/PHP-backend-777BB4?logo=php&logoColor=white)
![MySQL](https://img.shields.io/badge/MySQL-MySQLi-4479A1?logo=mysql&logoColor=white)
![JavaScript](https://img.shields.io/badge/JavaScript-ES6-F7DF1E?logo=javascript&logoColor=black)
![Bootstrap](https://img.shields.io/badge/Bootstrap-5.3-7952B3?logo=bootstrap&logoColor=white)
![Google Charts](https://img.shields.io/badge/Google%20Charts-gráficos-4285F4?logo=google&logoColor=white)
![Idioma](https://img.shields.io/badge/idioma-pt--BR-green)

</div>

---

## Sobre

O RPM Wear é um sistema web para uma loja de camisetas. Ele reúne o ponto de venda, o controle de estoque, os cadastros e os relatórios num só painel. O acesso depende do cargo de cada funcionário:

| Cargo | Acesso |
|---|---|
| **Vendedor** e **Caixa** | Vendas e clientes |
| **Estoquista** | Produtos e estoque |
| **Gerente** | Tudo, incluindo fornecedores, funcionários, dashboard e relatórios |

Quem tenta abrir uma página sem permissão vai para a tela de **Acesso negado**.

## Funcionalidades

### Acesso
- Login de funcionários, com senha guardada como hash SHA-256.
- Menu lateral que muda conforme o cargo, com a foto e o cargo de quem está logado.
- Logout.

### Vendas (ponto de venda)
- Busca da cliente pelo CPF.
- Carrinho com os produtos selecionados e opção de limpar.
- Formas de pagamento: Pix, dinheiro, cartão de crédito, cartão de débito ou boleto.
- Ao finalizar a venda, a quantidade em estoque é conferida e descontada.
- Lista de **vendas realizadas**, com visualização, edição e exclusão.

### Cadastros
Cadastro, visualização, edição e exclusão de:
- **clientes**, com nome, data de nascimento, CPF e telefone, e busca por nome;
- **produtos**, com nome, cor, gênero, tamanho (P a GG), quantidade, preço, fornecedor e foto;
- **fornecedores**, com nome, CNPJ, telefone, descrição e status ativo ou inativo;
- **funcionários**, com nome, data de nascimento, cargo, login, senha e foto, e aviso de login repetido.

### Estoque
- Total de peças em estoque, separado em masculinas e femininas.
- Lista paginada de produtos com imagem, cor, gênero, tamanho e quantidade, e busca por nome.

### Dashboard
- Total vendido em reais, peças vendidas e clientes cadastradas.
- Produtos mais vendidos.
- Vendas recentes.

### Relatórios e gráficos
- **Gráficos** (Google Charts):
  - desempenho de vendas por mês;
  - produtos vendidos, masculinos e femininos;
  - os 3 funcionários com mais vendas no mês;
  - produtos mais vendidos por mês.
- **Painel de relatórios:**
  - vendas;
  - produtos mais vendidos;
  - quantidade de vendas por funcionário;
  - clientes e fornecedores cadastrados.
- Exportação dos relatórios em **PDF** (html2pdf.js).

## Tecnologias

- **PHP:** regras do sistema e sessões.
- **MySQL** com **MySQLi** e PDO: banco de dados.
- **HTML, CSS e JavaScript:** interface e carrinho de vendas.
- **Bootstrap 5**, Boxicons, Font Awesome e Ionicons: layout e ícones.
- **Google Charts:** gráficos.
- **html2pdf.js:** exportação em PDF.

## Estrutura do projeto

```
projeto-main/
├── index.php              # Tela de login
├── classe/
│   ├── conexao.php        # Conexão com o banco
│   ├── acoes.php          # Login, logout e operações de cadastro, edição e exclusão
│   ├── class-funcionario.php
│   └── mensagem.php
├── pages/                 # Telas do sistema (vendas, estoque, dashboard, relatórios...)
│   └── forms/             # Formulários de criar, editar e visualizar
├── venda/                 # Processamento da venda e busca de produtos e clientes
└── src/
    ├── css/  javascript/  imagens/  template/
    ├── uploads/           # Fotos dos produtos e dos funcionários
    └── script.txt         # Script SQL: estrutura do banco e dados de exemplo
```

## Como rodar

**Pré-requisitos:** [XAMPP](https://www.apachefriends.org) ou outro servidor com PHP e MySQL.

1. Copie a pasta `projeto-main` para o `htdocs` do XAMPP com o nome **`projeto`**. O envio de imagens usa o caminho `/projeto/src/uploads/`.
2. Inicie o **Apache** e o **MySQL** pelo painel do XAMPP.
3. No phpMyAdmin, rode o conteúdo de `src/script.txt`. Ele cria o banco `rpm`, as tabelas e os dados de exemplo.
4. Se precisar, ajuste usuário e senha do banco em `classe/conexao.php`. O padrão do XAMPP é `root` sem senha.
5. Acesse **http://localhost/projeto**.

### Usuários de exemplo

Todos usam a senha `123`:

| Login | Cargo |
|---|---|
| `kaikysza` | Gerente |
| `aclara` | Caixa |
| `lsilva` | Vendedor |
| `galmeida` | Estoquista |

## Banco de dados

| Tabela | Conteúdo |
|---|---|
| `funcionarios` | Equipe, cargos e logins |
| `clientes` | Clientes da loja |
| `fornecedores` | Fornecedores e status |
| `produtos` | Peças, estoque e preço, ligadas a um fornecedor |
| `vendas` | Data, forma de pagamento, cliente e funcionário |
| `itens` | Produtos de cada venda, com preço e quantidade |

---

<div align="center">
<sub>Desenvolvido por <a href="https://github.com/kaikysza">kaikysza</a>.</sub>
</div>
