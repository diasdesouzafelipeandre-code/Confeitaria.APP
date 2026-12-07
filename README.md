# DoceGestão

Protótipo de sistema para gestão operacional e financeira de uma confeitaria artesanal.

Este projeto foi desenvolvido como **Projeto Integrador do curso de Bacharelado em Ciência de Dados da Universidade Virtual do Estado de São Paulo (UNIVESP)**, em parceria com um pequeno negócio gastronômico gerido pela proprietária Adriana.

- **Autor:** Felipe André Dias de Souza
- **Instituição:** Universidade Virtual do Estado de São Paulo (UNIVESP)
- **Ano:** 2026
- **Vídeo de apresentação:** https://youtu.be/aoX9T-w9NI0
- **Repositório:** https://github.com/diasdesouzafelipeandre-code/Confeitaria.APP

## Contexto do projeto

O empreendimento possuía fichas técnicas e controle de compras por lote, mas não contava com uma ferramenta centralizada para organizar clientes, pedidos, custos e capacidade produtiva. A expansão das vendas pelo Instagram poderia aumentar a demanda sem garantir margem suficiente ou tempo disponível de produção.

O protótipo foi elaborado com base em:

- Ciência de Dados aplicada;
- Teoria das Restrições;
- gestão da produção;
- Design Thinking;
- banco de dados relacional;
- interface simplificada para uso em microempresas.

## Objetivo

Centralizar a operação da confeitaria e apoiar decisões sobre pedidos, produção e formação de preço.

### Objetivos específicos

- Cadastrar clientes e centralizar o histórico de vendas;
- Organizar produtos, fichas técnicas e insumos;
- Calcular custos e margem de contribuição;
- Controlar estoque por lotes;
- Identificar o limite diário de produção;
- Registrar vendas, encomendas, gastos e perdas;
- Reduzir a dependência de informações dispersas no WhatsApp e nas redes sociais.

## Funcionalidades

### Gestão de clientes e pedidos

- Cadastro de clientes, telefone, origem e observações;
- Histórico de compras;
- Registro de vendas e encomendas;
- Controle de pagamento e entrega;
- Cancelamento de pedidos;
- Identificação de encomendas pendentes.

### Produtos e ficha técnica

- Cadastro de produtos e preços;
- Associação de insumos a cada receita;
- Definição do rendimento da receita;
- Cálculo de custo estimado por unidade;
- Histórico de alterações de custo e preço.

### Custos e margem

A margem de contribuição é calculada como:

```text
Margem de contribuição = Preço de venda - Custos variáveis
Índice de margem = Margem de contribuição / Preço de venda
```

O sistema considera custos de insumos e outros gastos de acordo com os fluxos disponíveis em cada versão.

### Estoque e produção

- Cadastro de ingredientes por grama, mililitro ou unidade;
- Controle de estoque mínimo;
- Compras registradas como lotes;
- Preço esperado por média ponderada;
- Baixa de estoque pelo método FIFO;
- Custo real de produção;
- Registro de perdas e desperdícios.

### Relatórios

- Resumo mensal de receita, custos, lucro e caixa;
- Lucro por produto;
- Melhores clientes;
- Receita por origem;
- Panorama de custos dos produtos;
- Lista de compras e produção.

## Arquitetura

O projeto possui duas formas de uso:

1. **Aplicação local via terminal e SQLite** — implementada em `main.py`, com banco local em `negocio.db`.
2. **Interface web com API Flask e Supabase** — interface em `static/index.html`, API em `server.py` e banco PostgreSQL hospedado no Supabase.

Estrutura principal:

```text
main.py                 Aplicação local em terminal
server.py               API Flask da versão web
test_program.py         Testes básicos das regras de estoque e custo
confeitaria/
  core.py               Regras de domínio
  repository.py         Conexão PostgreSQL
static/
  index.html            Interface web
  supabase-config.js    Configuração pública do Supabase
supabase/
  schema.sql            Estrutura das tabelas
  access.sql            RLS, autorização e funções SQL
  functions/api/        Edge Function da API
  DEPLOY.md             Procedimento de implantação
```

## Requisitos

- Python 3.8 ou superior;
- `pip`;
- PostgreSQL/Supabase apenas para utilizar a versão web;
- navegador moderno para a interface web.

## Execução local

Instale as dependências:

```powershell
py -m pip install -r requirements.txt
```

Inicie a aplicação local em modo terminal:

```powershell
py main.py
```

Os dados serão armazenados automaticamente em `negocio.db`.

Para usar outro banco SQLite:

```powershell
$env:NEGOCIO_DB="C:\caminho\para\negocio.db"
py main.py
```

## Execução da versão web

Configure a variável de conexão PostgreSQL:

```powershell
$env:DATABASE_URL="postgresql://usuario:senha@host:porta/banco"
```

Configure também a autenticação do Supabase:

```powershell
$env:SUPABASE_URL="https://seu-projeto.supabase.co"
$env:SUPABASE_ANON_KEY="sua-chave-publica"
$env:SUPABASE_ALLOWED_EMAILS="email-autorizado@exemplo.com"
py server.py
```

A aplicação ficará disponível em:

```text
http://127.0.0.1:5000
```

As instruções completas de banco de dados, autenticação e implantação estão em [`supabase/DEPLOY.md`](supabase/DEPLOY.md).

## Testes

Execute os testes básicos disponíveis no projeto:

```powershell
py test_program.py
```

Os testes cobrem preço médio ponderado, consumo FIFO de lotes e custo estimado de receita.

## Banco de dados

As entidades principais são:

- `clientes`
- `produtos`
- `ingredientes`
- `lotes`
- `receitas`
- `itens_receita`
- `vendas`
- `itens_venda`
- `producoes`
- `gastos`
- `perdas`

O SQLite é adequado ao uso local e ao protótipo. O PostgreSQL/Supabase permite a evolução para uma aplicação web com autenticação e acesso remoto.

## Segurança

- Não coloque a chave `service_role` ou uma chave `sb_secret_` no navegador;
- Use somente a chave pública/anon para `static/supabase-config.js`;
- Mantenha `DATABASE_URL` e variáveis sensíveis fora do repositório;
- Configure `SUPABASE_ALLOWED_EMAILS` com os usuários autorizados;
- Utilize RLS e as políticas definidas em `supabase/access.sql`.

## Limitações e trabalhos futuros

O projeto foi desenvolvido e validado como protótipo. A validação final da usabilidade foi realizada com terceiros microempreendedores, devido à ausência de resposta da proprietária inicialmente envolvida no estudo.

Possíveis evoluções incluem:

- Interface web responsiva como SaaS;
- Monitoramento diário de horas de forno e capacidade produtiva;
- Integração com WhatsApp ou APIs de mensagens;
- Painéis gerenciais;
- Controle financeiro mais completo;
- Notificações automáticas de pedidos;
- Implantação em ambiente de produção com testes integrados.

## Relatório acadêmico

O relatório técnico-científico apresentado à UNIVESP descreve o diagnóstico do pequeno negócio, a fundamentação teórica, a metodologia de Design Thinking, os requisitos, os resultados e as considerações finais do Projeto Integrador.

## Avaliação da UNIVESP

**Nota:** 10,00 / 10,00  
**Avaliado em:** sábado, 21 de novembro de 2026  
**Avaliado por:** Fabio Alan De Souza

### Comentários de feedback

> O estudante desenvolveu integralmente o projeto sozinho, demonstrando dedicação, autonomia e capacidade de superar dificuldades. Apresentou um aplicativo funcional, bem estruturado e de grande utilidade prática para pequenos empreendedores do setor de confeitaria e panificação.
>
> A solução vai além de um protótipo superficial, oferecendo funcionalidades para controle de ingredientes, elaboração de receitas, cálculo dos custos de produção, apoio à precificação, cadastro de clientes e gerenciamento de pedidos.
>
> O vídeo foi muito bem apresentado, com demonstração clara e detalhada do funcionamento do sistema, evidenciando o domínio do estudante sobre o trabalho desenvolvido.
>
> Destaco também a iniciativa de buscar alternativas para validação com outros usuários após a perda de contato com a comunidade externa inicial.
>
> O projeto demonstra aplicação efetiva dos conhecimentos adquiridos, apresenta potencial de utilização por outros microempreendedores e evidencia o excelente comprometimento do estudante durante todo o processo.
