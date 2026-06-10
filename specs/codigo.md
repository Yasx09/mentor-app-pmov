# Verification Code Page Specification

## Objetivo

Tela responsável pela validação do código enviado para o e-mail do usuário durante o processo de recuperação de senha.

O usuário deverá inserir um código OTP (One-Time Password) de 5 dígitos para continuar o processo.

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

Card de Verificação

↓

Botão Confirmar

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
* Ocupa toda a viewport

---

# Botão Voltar

## Posição

Canto superior esquerdo.

## Aparência

```css
width: 36px;
height: 36px;
border-radius: 50%;
background: transparent;
border: none;
```

## Comportamento

Ao clicar:

* Retornar para a tela de recuperação de senha

---

# Mascote

## Posição

Centralizado acima do card principal.

## Características

* Mesmo mascote utilizado nas telas anteriores
* Polvo amigável
* Flat Design
* Turquesa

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

## Sombra

```css
box-shadow: 0px 2px 10px rgba(0,0,0,0.05);
```

## Largura

```css
width: 85%;
```

---

# Título

Texto:

```text
Enviamos um código para seu e-mail!
```

## Estilo

```css
font-size: 18px;
font-weight: 600;
text-align: center;
color: #4A4A4A;
line-height: 1.4;
```

---

# Descrição

Texto:

```text
Insira nos campos abaixo o código de confirmação.
```

## Estilo

```css
font-size: 12px;
color: #8D9598;
text-align: center;
line-height: 1.5;
```

---

# Área OTP

## Estrutura

Cinco campos individuais posicionados horizontalmente.

Exemplo:

```text
[1] [2] [3] [4] [5]
```

---

# Campo OTP

## Quantidade

```text
5 dígitos
```

## Aparência

```css
width: 44px;
height: 44px;
background: #F5B562;
border: none;
border-radius: 12px;
text-align: center;
font-size: 18px;
font-weight: 600;
color: #FFFFFF;
```

---

## Comportamento

Cada campo deve aceitar:

```text
Apenas 1 número
```

Ao preencher:

```text
Mover automaticamente para o próximo campo
```

Ao apagar:

```text
Voltar para o campo anterior
```

---

## Estados

### Campo Ativo

```css
outline: 2px solid #22D3C5;
```

### Campo Preenchido

```css
background: #F5B562;
color: #FFFFFF;
```

---

# Reenviar Código

## Texto

```text
Não recebeu o código?
```

---

## Link

```text
Reenviar código
```

---

## Estilo

```css
color: #22D3C5;
font-weight: 500;
font-size: 12px;
```

---

## Comportamento

Ao clicar:

* Solicitar novo código.
* Reiniciar contador.

---

# Contador

## Exibição

```text
Reenviar em 00:30
```

---

## Estilo

```css
font-size: 12px;
color: #8D9598;
```

---

## Comportamento

* Inicia em 30 segundos.
* Após chegar em zero, habilita o botão de reenvio.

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
width: 100%;
background: #22D3C5;
border-radius: 999px;
border: none;
color: white;
font-weight: 600;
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

## Entre Descrição e OTP

```css
20px
```

---

## Entre OTP e Reenvio

```css
16px
```

---

## Entre Reenvio e Botão

```css
16px
```

---

# Validações

## Código

Obrigatório.

Deve conter:

```text
Exatamente 5 dígitos
```

---

## Erro

Mensagem:

```text
Código inválido ou expirado.
```

---

# Fluxo de Navegação

## Sucesso

Ao clicar em Confirmar:

1. Validar código.
2. Verificar correspondência com o código enviado.
3. Redirecionar para tela de Nova Senha.

---

## Falha

Caso o código esteja incorreto:

1. Exibir mensagem de erro.
2. Limpar campos.
3. Permitir nova tentativa.

---

# Responsividade

## Base

```css
375px
```

## Compatibilidade

```css
320px - 480px
```

---

# Componentes Reutilizáveis

Esta tela deve utilizar:

* BackButton
* AppMascot
* OTPInput
* PrimaryButton
* CountdownTimer

Todos os componentes devem ser independentes e reutilizáveis.

---

# Observação Importante

O layout deve ser extremamente semelhante ao protótipo.

Priorizar:

* OTP centralizado.
* Campos quadrados arredondados.
* Muito espaço em branco.
* Hierarquia visual limpa.
* Aparência amigável.
* Processo intuitivo para o usuário.

O foco visual da tela deve estar nos cinco campos de código.


# Expo Router Navigation

## Arquivo da Rota

Esta tela deve ser criada em:

```text
app/verification-code.tsx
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

Retornar para:

```text
forgot-password.tsx
```

---

## Botão Confirmar

Ao clicar em:

```text
Confirmar
```

validar se os 5 dígitos foram preenchidos.

---

## Validação

```tsx
if (code.length !== 5) {
  Alert.alert(
    "Erro",
    "Digite o código completo."
  );
  return;
}
```

---

## Navegação após Sucesso

Caso o código seja válido:

```tsx
router.push("/reset-password");
```

---

## Reenviar Código

Ao clicar em:

```text
Reenviar código
```

Executar função responsável por reenviar o OTP.

Exemplo:

```tsx
handleResendCode();
```

---

## Rotas Relacionadas

```text
app/
│
├── index.tsx
├── signup.tsx
├── forgot-password.tsx
├── verification-code.tsx
├── reset-password.tsx
├── home.tsx
```

---

## Dependências Esperadas

A implementação deve utilizar:

* React Native
* Expo
* Expo Router

Não utilizar React Navigation.

---

## Comportamentos Esperados

* Avançar automaticamente para o próximo campo OTP.
* Voltar para o campo anterior ao apagar.
* Permitir colar os 5 dígitos de uma única vez.
* Exibir Alert.alert() caso o código esteja incompleto.
