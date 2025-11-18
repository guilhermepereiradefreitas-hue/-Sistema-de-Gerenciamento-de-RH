# Sistema de Gerenciamento de RH

## Descrição

Este é um sistema de gerenciamento de Recursos Humanos (RH) completo, desenvolvido como uma aplicação de página única (SPA) em HTML, CSS (Tailwind CSS) e JavaScript. O sistema permite a gestão de funcionários, folhas de pagamento, licenças e usuários.

## Funcionalidades

O sistema oferece as seguintes funcionalidades:

- **Autenticação de Usuário**: Tela de login para acesso seguro ao sistema.
- **Dashboard Principal**: Visão geral com acesso rápido a todas as funcionalidades.
- **Gerenciamento de Funcionários**:
  - Cadastro de novos funcionários com informações detalhadas (nome, CPF, cargo, departamento, salário, etc.).
  - Lista de funcionários cadastrados.
  - Geração de contracheques individuais com cálculo de proventos e descontos (INSS, IRRF, etc.).
  - Exclusão de funcionários.
- **Gerenciamento de Licenças**:
  - Solicitação de licenças para funcionários (Férias, Médica, Maternidade, etc.).
  - Lista de licenças solicitadas com status (Pendente, Aprovada, Rejeitada).
  - Aprovação ou rejeição de solicitações de licença.
- **Painel do Gerente**:
  - Visualização de pedidos de licença pendentes.
  - Acompanhamento da equipe em licença.
- **Dados Corporativos**:
  - Estatísticas sobre a folha de pagamento, total de funcionários, impostos (INSS, FGTS).
  - Distribuição de funcionários por departamento.
- **Gerenciamento de Usuários**:
  - Criação de novos usuários para acesso ao sistema.
  - Lista de usuários cadastrados.

## Como Iniciar

Para iniciar o sistema, basta abrir o arquivo `Index.html` em um navegador web moderno.

```bash
# Exemplo de como abrir no Windows
start Index.html

# Exemplo de como abrir no macOS
open Index.html

# Exemplo de como abrir no Linux
xdg-open Index.html
```

## Como Usar

1.  **Login**:
    - Use o usuário padrão `admin` com a senha `124578` para o primeiro acesso.
    - Novos usuários podem ser criados na seção "Gerenciar Usuários".

2.  **Navegação**:
    - Utilize os botões no cabeçalho para navegar entre as diferentes seções do sistema.

3.  **Cadastro de Funcionário**:
    - Clique em "+ Novo Funcionário".
    - Preencha o formulário com os dados do funcionário e clique em "Salvar Funcionário".

4.  **Gerar Contracheque**:
    - Na "Lista de Funcionários", clique no botão "Contracheque" ao lado do funcionário desejado.

5.  **Solicitar Licença**:
    - Clique em "Solicitar Licença".
    - Selecione o funcionário, o tipo de licença, as datas e o motivo.
    - Clique em "Enviar Solicitação".

## Tecnologias Utilizadas

- **HTML5**: Estrutura da aplicação.
- **Tailwind CSS**: Estilização da interface.
- **JavaScript**: Lógica da aplicação e interatividade.

## Autor

- **Guilherme Pereira**

## Licença

© 2025 Guilherme Pereira - Todos os direitos reservados.
