# Signup Page Specification

## Objetivo

Tela responsável pelo cadastro de novos usuários na plataforma Mentor.

O design deve seguir a mesma identidade visual da tela de Login, transmitindo simplicidade, acessibilidade e acolhimento para novos estudantes e professores.

---

# Layout Geral

## Tipo

Mobile First

## Estrutura

Fluxo vertical:

Mascote

↓

Card de Cadastro

↓

Link para Login

---

# Background

Cor principal:

```css
#D7E9EA
```

Características:

* Cor sólida
* Sem gradientes
* Sem imagens de fundo
* Ocupa toda a tela

---

# Mascote

## Posição

Centralizado horizontalmente acima do formulário.

## Características

* Polvo amigável
* Flat Design
* Cor turquesa
* Mesmo utilizado na tela de Login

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

## Comportamento

* Centralizado horizontalmente
* Aproximadamente 85% da largura da tela
* Sombra leve

```css
box-shadow: 0px 2px 10px rgba(0,0,0,0.05);
```

---

# Título

Texto:

```text
Criar Conta
```

## Estilo

```css
font-size: 18px;
font-weight: 600;
color: #4A4A4A;
```

---

# Seletor de Perfil

## Objetivo

Permitir que o usuário escolha entre Aluno ou Professor.

## Layout

Dois botões horizontais posicionados lado a lado.

---

## Botão Ativo

Exemplo:

```text
Sou Aluno
```

### Estilo

```css
background: #22D3C5;
color: white;
border-radius: 999px;
height: 28px;
padding: 0 16px;
font-size: 11px;
font-weight: 500;
border: none;
```

---

## Botão Inativo

Exemplo:

```text
Sou Professor
```

### Estilo

```css
background: #EAF5F6;
color: #7F8C8D;
border-radius: 999px;
height: 28px;
padding: 0 16px;
border: none;
```

---

# Campo Nome Completo

## Tipo

text

## Ícone

Usuário

## Placeholder

```text
Seu nome
```

## Aparência

```css
height: 40px;
background: #EAF5F6;
border-radius: 999px;
border: none;
```

---

# Campo Email

## Tipo

email

## Ícone

Envelope

## Placeholder

```text
seu@email.com
```

## Aparência

Mesmo padrão dos demais inputs.

---

# Campo Senha

## Tipo

password

## Estrutura

* Ícone cadeado à esquerda
* Botão visualizar senha à direita

## Placeholder

```text
************
```

## Aparência

Mesmo padrão dos demais inputs.

---

# Área de Termos

## Estrutura

Checkbox à esquerda.

Texto à direita.

---

## Texto

```text
Concordo com os Termos de Uso e Política de Privacidade
```

---

## Comportamento

"Termos de Uso" e "Política de Privacidade" devem ser clicáveis.

---

## Estilo

```css
font-size: 10px;
color: #7F8C8D;
```

Links:

```css
color: #22D3C5;
font-weight: 500;
```

---

# Botão Principal

Texto:

```text
Criar Conta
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

100%

---

# Rodapé

Texto:

```text
Já tem uma conta?
```

Abaixo:

```text
Faça login
```

---

## Estilo do Link

```css
color: #22D3C5;
font-weight: 500;
```

---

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

## Entre Checkbox e Botão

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

# Validações

## Nome

* Obrigatório
* Mínimo de 3 caracteres

## Email

* Obrigatório
* Formato válido

## Senha

* Obrigatória
* Mínimo de 8 caracteres

## Termos

* Usuário deve aceitar os termos para habilitar o botão

---

# Responsividade

Largura base:

```css
375px
```

Compatível com:

```css
320px - 480px
```

Todos os componentes devem manter proporção, alinhamento e espaçamento em telas menores.

# Expo Router Navigation

## Arquivo da Rota

Esta tela deve ser criada em:

```text
app/signup.tsx
```

---

## Navegação

Utilizar Expo Router.

Importar:

```tsx
import { router } from "expo-router";
```

---

## Navegar para Login

Ao clicar em:

```text
Faça login
```

executar:

```tsx
router.push("/");
```

ou

```tsx
router.back();
```

caso o usuário tenha vindo da tela de Login.

---

## Navegação após Cadastro

Ao clicar em:

```text
Criar Conta
```

validar os campos obrigatórios.

Caso todos estejam preenchidos:

```tsx
router.push("/home");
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

## Validação Básica

Antes de navegar:

```tsx
if (!name || !email || !password) {
  Alert.alert(
    "Erro",
    "Preencha todos os campos."
  );
  return;
}
```

---

## Dependências Esperadas

A implementação deve utilizar:

* React Native
* Expo
* Expo Router

Não utilizar React Navigation.

