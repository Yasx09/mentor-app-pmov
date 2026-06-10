# Forgot Password Page Specification

## Objetivo

Tela responsável por iniciar o processo de recuperação de senha.

O usuário deve informar seu endereço de e-mail para receber um código de verificação.

A interface deve transmitir segurança, simplicidade e clareza.

---

# Layout Geral

## Tipo

Mobile First

## Estrutura

Fluxo vertical:

Botão Voltar

↓

Mascote

↓

Card de Recuperação

---

# Background

Cor principal:

```css
background: #D7E9EA;
```

Características:

* Cor sólida
* Sem gradientes
* Sem imagens
* Ocupa toda a tela

---

# Botão Voltar

## Posição

Canto superior esquerdo.

## Ícone

Seta para esquerda.

Exemplo:

```text
←
```

---

## Aparência

```css
width: 36px;
height: 36px;
border-radius: 50%;
background: transparent;
border: none;
```

---

## Comportamento

Ao clicar:

* Retornar para a tela Login

---

# Mascote

## Posição

Centralizado horizontalmente.

Acima do card principal.

---

## Características

* Polvo amigável
* Flat Design
* Cor turquesa
* Mesmo utilizado nas demais telas

---

## Tamanho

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

---

## Sombra

```css
box-shadow: 0px 2px 10px rgba(0,0,0,0.05);
```

---

## Largura

```css
width: 85%;
```

---

# Título

Texto:

```text
Esqueceu a senha?
```

---

## Estilo

```css
font-size: 18px;
font-weight: 600;
color: #4A4A4A;
```

---

# Descrição

Texto:

```text
Confirme seu e-mail para receber um código de recuperação.
```

---

## Estilo

```css
font-size: 12px;
color: #8D9598;
line-height: 1.5;
```

---

# Campo Email

## Tipo

email

---

## Ícone

Envelope

Posicionado à esquerda.

---

## Placeholder

```text
seu@email.com
```

---

## Aparência

```css
height: 40px;
background: #EAF5F6;
border-radius: 999px;
border: none;
padding: 0 16px;
```

---

# Botão Principal

Texto:

```text
Confirmar
```

---

## Aparência

```css
height: 42px;
background: #22D3C5;
border-radius: 999px;
border: none;
color: white;
font-weight: 600;
```

---

## Largura

```css
width: 100%;
```

---

# Espaçamentos

## Entre Mascote e Card

```css
24px
```

---

## Entre Título e Descrição

```css
8px
```

---

## Entre Descrição e Campo

```css
16px
```

---

## Entre Campo e Botão

```css
16px
```

---

# Validações

## Email

Obrigatório.

Verificar:

```text
Formato válido de e-mail
```

---

## Erro

Caso o e-mail seja inválido:

```text
Digite um endereço de e-mail válido.
```

---

# Estados

## Campo em foco

```css
outline: 2px solid #22D3C5;
```

---

## Botão Hover

```css
background: #1BC0B4;
```

---

## Botão Desabilitado

```css
background: #B8D9D6;
```

---

# Fluxo de Navegação

## Sucesso

Ao clicar em "Confirmar":

1. Validar e-mail.
2. Enviar código de recuperação.
3. Navegar para tela de Verificação de Código.

---

## Cancelamento

Ao clicar no botão voltar:

1. Retornar para Login.

---

# Responsividade

## Base

```css
375px
```

---

## Compatibilidade

```css
320px - 480px
```

Todos os componentes devem manter alinhamento e proporções em telas menores.

---

# Componentes Reutilizáveis

A tela deve utilizar:

* BackButton
* AppMascot
* CustomInput
* PrimaryButton

Todos os componentes devem ser reutilizáveis em outras telas do aplicativo.

---

# Observação Importante

O design deve permanecer extremamente simples e limpo, seguindo a mesma identidade visual das telas de Login e Cadastro.

Priorizar:

* Poucos elementos na tela.
* Muito espaço em branco.
* Foco total na ação de recuperação de senha.
* Aparência amigável e moderna.


# Expo Router Navigation

## Arquivo da Rota

Esta tela deve ser criada em:

```text
app/forgot-password.tsx
```

---

## Navegação

Utilizar Expo Router.

Importar:

```tsx
import { router } from "expo-router";
```

---

## Botão Voltar

Ao clicar na seta de voltar:

```tsx
router.back();
```

O usuário deve retornar para a tela de Login.

---

## Botão Confirmar

Ao clicar em:

```text
Confirmar
```

validar o campo de e-mail.

---

## Validação

```tsx
if (!email) {
  Alert.alert(
    "Erro",
    "Digite seu e-mail."
  );
  return;
}
```

---

## Validação de Formato

```tsx
if (!email.includes("@")) {
  Alert.alert(
    "Erro",
    "Digite um e-mail válido."
  );
  return;
}
```

---

## Navegação após Confirmação

Caso o e-mail seja válido:

### Se você estiver seguindo apenas o enunciado da atividade:

```tsx
router.push("/home");
```

ou exibir um alerta de sucesso.

### Se estiver implementando o fluxo completo:

```tsx
router.push("/verification-code");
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

## Configuração do Input

### Campo E-mail

```tsx
keyboardType="email-address"
autoCapitalize="none"
```

---

## Comportamentos Esperados

* Validar se o campo está preenchido.
* Validar formato básico de e-mail.
* Exibir Alert.alert() em caso de erro.
* Permitir retorno para Login.
* Navegação funcionando com Expo Router.

---

## Fluxo Esperado

```text
Login
   ↓
Recuperação de Senha
   ↓
(Código de Verificação - opcional)
   ↓
Home ou Próxima Etapa
```

Esta tela deve permitir que o usuário inicie o processo de recuperação de senha de forma simples e intuitiva.
