# 🍟 Pastel da Hora - Sistema de Pedidos Online

Sistema web simples e interativo para pedidos de pastel, com carrinho dinâmico, personalização de produtos e envio direto via WhatsApp.

---

## 🚀 Funcionalidades

### 🛒 Carrinho de Compras
- Adição e remoção de itens com controle de quantidade
- Cálculo automático do total
- Lista dinâmica dos itens selecionados

### 📦 Pedido via WhatsApp
- Geração automática da mensagem formatada
- Envio direto para número configurado
- Inclusão de:
  - Nome do cliente
  - Endereço
  - Forma de pagamento
  - Itens do pedido
  - Total

### 🧑‍🍳 Pastel Customizado
- Montagem personalizada com múltiplos sabores
- Preço dinâmico baseado nos adicionais
- Validação (mínimo de 1 ingrediente)

### 🖼️ Lightbox de Imagens
- Clique na imagem do produto para ampliar
- Fechamento automático após 2 segundos
- Suporte a tecla `ESC` e clique fora

### ⏰ Controle de Horário
- Funcionamento apenas:
  - Sexta e Sábado
  - Das 18h às 22h
- Bloqueio automático de pedidos fora do horário
- Exibição de modal "Loja Fechada"

### 🔔 Sistema de Avisos
- Feedback visual para o usuário:
  - Sucesso
  - Erro
  - Informações

---

## 🧠 Como Funciona

### Inicialização
Ao carregar a página (`DOMContentLoaded`):
- Captura os elementos do DOM
- Inicializa eventos de botões
- Calcula o total
- Verifica horário da loja
- Ativa o sistema de personalização

---

## 🔧 Principais Funções

### `calcularTotal()`
Calcula o valor total do carrinho com base na quantidade e preço dos itens.

### `alterarQtd(botao, delta)`
Incrementa ou decrementa a quantidade de um item.

### `enviarWhatsApp()`
Gera a mensagem do pedido e abre o WhatsApp com os dados preenchidos.

### `verificarHorario()`
Controla se a loja está aberta ou fechada e habilita/desabilita o botão de pedido.

### `limparCarrinho()`
Reseta todos os dados do pedido e formulário.

### `finalizarPedido()`
Direciona o usuário e dispara o envio para o WhatsApp.

---

## 🎨 Customização de Produto

### `setupCustomPastel()`
Configura os eventos do pastel customizado.

### `atualizarPrecoCustom()`
Atualiza o preço com base nos adicionais selecionados.

### `adicionarCustomAoCarrinho()`
Cria dinamicamente um item personalizado e adiciona ao carrinho.

---

## 💰 Formatação de Valores

Utiliza `Intl.NumberFormat` para formatar valores em Real (BRL):

```js
new Intl.NumberFormat('pt-BR', { style: 'currency', currency: 'BRL' })