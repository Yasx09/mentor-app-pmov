# Login Page Specification

## Objetivo

Tela responsável pela autenticação do usuário.

O design deve transmitir simplicidade, confiança e acessibilidade, utilizando elementos suaves e amigáveis voltados para uma plataforma educacional.

---

# Layout Geral

## Tipo

Mobile First

## Estrutura

A tela deve possuir:

1. Fundo colorido ocupando toda a viewport.
2. Mascote centralizado na parte superior.
3. Card branco centralizado contendo formulário.
4. Área inferior para navegação até cadastro.

Fluxo vertical:

Mascote

↓

Card de Login

↓

Link para Cadastro

---

# Background

Cor:

```css
#D7E9EA
```

Características:

* Cor sólida.
* Sem gradientes.
* Sem texturas.
* Deve ocupar 100% da tela.

---

# Mascote

## Posição

Centralizado horizontalmente.

Localizado acima do card principal.

## Características

* Polvo estilizado.
* Flat Design.
* Cor predominante turquesa.
* Sem sombras fortes.
* Aspecto amigável.

## Tamanho

Aproximadamente:

```css
width: 100px;
height: auto;
```

---

# Card Principal

## Aparência

```css
background: #FFFFFF;
border-radius: 20px;
padding: 24px;
```

## Comportamento

* Centralizado horizontalmente.
* Largura aproximada de 85% da tela.
* Sombra extremamente suave.

Exemplo:

```css
box-shadow: 0px 2px 10px rgba(0,0,0,0.05);
```

---

# Título

Texto:

Entrar

## Estilo

```css
font-size: 18px;
font-weight: 600;
color: #4A4A4A;
```

Posicionado no topo do card.

---

# Campo Email

## Tipo

email

## Estrutura

Input com ícone à esquerda.

### Ícone

Envelope

Cor:

```css
#9AA5A9
```

### Campo

Placeholder:

```text
seu@email.com
```

### Aparência

```css
height: 40px;
background: #EAF5F6;
border-radius: 999px;
border: none;
```

---

# Campo Senha

## Tipo

password

## Estrutura

Ícone à esquerda.

Botão visualizar senha à direita.

### Placeholder

```text
************
```

### Aparência

Mesmo padrão do campo email.

---

# Link Recuperação de Senha

Texto:

```text
Esqueceu a senha?
```

## Estilo

```css
color: #22D3C5;
font-size: 12px;
font-weight: 500;
```

## Posicionamento

Alinhado à direita.

Abaixo do campo senha.

---

# Botão Principal

Texto:

```text
Entrar
```

## Aparência

```css
height: 42px;
background: #22D3C5;
border-radius: 999px;
border: none;
color: white;
font-weight: 600;
```

## Largura

100% do card.

---

# Rodapé

Texto:

```text
Não tem uma conta?
```

Abaixo:

```text
Cadastre-se
```

## Estilo do Link

```css
color: #22D3C5;
font-weight: 500;
```

## Posicionamento

Centralizado.

---

# Espaçamentos

## Entre Mascote e Card

```css
24px
```

## Entre Campos

```css
12px
```

## Entre Botão e Rodapé

```css
16px
```

---

# Estados

## Campo em Foco

```css
outline: 2px solid #22D3C5;
```

## Botão Hover

Escurecer levemente:

```css
#1BC0B4
```

## Botão Desabilitado

```css
background: #B8D9D6;
```

---

# Responsividade

Projetado para largura base:

```css
375px
```

Deve funcionar entre:

```css
320px - 480px
```

Todos os componentes devem se adaptar proporcionalmente sem quebrar layout.

# Expo Router Navigation

## Arquivo da Rota

Esta tela deve ser criada em:

```text
app/index.tsx
```

---

## Navegação

Utilizar Expo Router.

Importar:

```tsx
import { router } from "expo-router";
```

---

## Botão Entrar

Ao clicar em:

```text
Entrar
```

validar os campos obrigatórios.

---

## Validação

```tsx
if (!email || !password) {
  Alert.alert(
    "Erro",
    "Preencha todos os campos."
  );
  return;
}
```

---

## Navegação após Login

Caso os campos estejam preenchidos:

```tsx
router.push("/home");
```

O usuário deve ser redirecionado para a tela Home.

---

## Link Cadastro

Ao clicar em:

```text
Cadastre-se
```

executar:

```tsx
router.push("/signup");
```

---

## Link Recuperação de Senha

Ao clicar em:

```text
Esqueceu a senha?
```

executar:

```tsx
router.push("/forgot-password");
```

---

## Rotas Relacionadas

```text
app/
│
├── index.tsx              → Login
├── signup.tsx             → Cadastro
├── forgot-password.tsx    → Recuperação
├── home.tsx               → Home
```

---

## Dependências Esperadas

A implementação deve utilizar:

* React Native
* Expo
* Expo Router

Não utilizar React Navigation.

---

## Configurações dos Inputs

### Campo E-mail

```tsx
keyboardType="email-address"
autoCapitalize="none"
```

---

### Campo Senha

```tsx
secureTextEntry={true}
```

---

## Comportamentos Esperados

* Validar campos vazios antes de navegar.
* Exibir Alert.alert() em caso de erro.
* Navegar corretamente para Cadastro.
* Navegar corretamente para Recuperação de Senha.
* Navegar corretamente para Home após login.
* Manter a navegação fluida utilizando Expo Router.

---

## Fluxo Esperado

```text
Login
├── Cadastro
├── Recuperação de Senha
└── Home
```

A tela de Login deve funcionar como ponto de entrada principal do aplicativo.

