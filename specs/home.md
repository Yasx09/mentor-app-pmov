# Home Page Specification

## Objetivo

Tela principal da plataforma Mentor.

Esta página deve funcionar como dashboard do aluno, apresentando informações rápidas sobre progresso, estatísticas e acesso aos conteúdos em andamento.

O design deve transmitir organização, motivação e progresso acadêmico.

---

# Layout Geral

## Tipo

Mobile First

## Estrutura

Fluxo vertical:

Header

↓

Barra de Pesquisa

↓

Boas-vindas

↓

Cards de Estatísticas

↓

Seção Continue Aprendendo

↓

Conteúdo adicional futuro

---

# Background

Cor principal:

```css
background: #D7E9EA;
```

Características:

* Fundo sólido
* Sem gradientes
* Sem imagens
* Ocupa toda a viewport

---

# Área Segura

## Padding Geral

```css
padding: 20px;
```

Todos os elementos devem respeitar margens internas consistentes.

---

# Header

## Layout

Container horizontal.

```text
[ Mentor ]                     [ Avatar ]
```

---

## Nome da Plataforma

Texto:

```text
Mentor
```

### Estilo

```css
font-size: 22px;
font-weight: 700;
color: #4A4A4A;
```

---

## Avatar

### Estrutura

Imagem circular.

### Estilo

```css
width: 36px;
height: 36px;
border-radius: 50%;
```

### Comportamento

Ao clicar:

* Abrir Perfil
* Ou Menu de Configurações

---

# Barra de Pesquisa

## Estrutura

Input horizontal ocupando quase toda largura.

### Placeholder

```text
Buscar cursos, mentores ou tópicos...
```

---

## Aparência

```css
height: 36px;
background: #FFFFFF;
border-radius: 999px;
border: none;
padding: 0 16px;
```

---

## Ícone

Lupa posicionada à esquerda.

Cor:

```css
#A0A0A0
```

---

# Seção Boas-vindas

## Título

Texto:

```text
Olá, {nomeUsuario}! 👋
```

Exemplo:

```text
Olá, Yas! 👋
```

---

## Estilo

```css
font-size: 18px;
font-weight: 600;
color: #4A4A4A;
```

---

## Subtítulo

Texto:

```text
Continue sua jornada de aprendizado
```

---

## Estilo

```css
font-size: 12px;
color: #8D9598;
```

---

# Cards de Estatísticas

## Layout

Empilhados verticalmente.

```text
┌─────────────────────┐
│ Cursos Feitos       │
└─────────────────────┘

┌─────────────────────┐
│ Horas Estudadas     │
└─────────────────────┘

┌─────────────────────┐
│ Conquistas          │
└─────────────────────┘
```

Espaçamento:

```css
gap: 12px;
```

---

# Card de Estatística

## Aparência

```css
background: #FFFFFF;
border-radius: 16px;
padding: 14px;
```

---

## Layout Interno

```text
[Ícone]

[Valor]

[Descrição]
```

---

## Ícone

Posicionado à esquerda.

Container:

```css
width: 36px;
height: 36px;
border-radius: 12px;
```

---

# Card Cursos Feitos

## Ícone

Livro ou cursos.

Container:

```css
background: rgba(34,211,197,0.15);
```

Ícone:

```css
color: #22D3C5;
```

---

## Texto

```text
Cursos Feitos
```

---

## Valor

Valor dinâmico.

Exemplo:

```text
8
```

---

# Card Horas Estudadas

## Ícone

Relógio.

Container:

```css
background: rgba(255,165,0,0.15);
```

---

## Valor

Exemplo:

```text
47
```

---

## Texto

```text
Horas Estudadas
```

---

# Card Conquistas

## Ícone

Medalha, troféu ou prêmio.

Container:

```css
background: rgba(34,211,197,0.15);
```

---

## Valor

Exemplo:

```text
12
```

---

## Texto

```text
Conquistas
```

---

# Seção Continue Aprendendo

## Título

Texto:

```text
Continue Aprendendo
```

---

## Estilo

```css
font-size: 15px;
font-weight: 600;
color: #4A4A4A;
```

---

# Container Principal

## Aparência

```css
background: #FFFFFF;
border-radius: 18px;
padding: 16px;
min-height: 180px;
```

---

## Objetivo

Exibir cursos que o usuário iniciou e ainda não concluiu.

---

# Card de Curso (Futuro)

Estrutura prevista:

```text
[Imagem]

Título do Curso

Progresso

Barra de progresso

Botão Continuar
```

---

## Barra de Progresso

```css
height: 8px;
border-radius: 999px;
```

---

## Cor da Barra

```css
#22D3C5
```

---

# Estados

## Pesquisa em foco

```css
outline: 2px solid #22D3C5;
```

---

## Card pressionado

```css
transform: scale(0.98);
```

---

## Avatar pressionado

```css
opacity: 0.8;
```

---

# Acessibilidade

* Todos os ícones devem possuir labels.
* Todos os botões devem possuir área mínima de toque de 44px.
* Contraste adequado entre textos e fundo.
* Compatível com leitores de tela.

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

* SearchBar
* StatisticCard
* CourseCard
* UserAvatar
* ProgressBar

Todos os componentes devem ser independentes e reutilizáveis em outras telas do aplicativo.

---

# Observação Importante

O layout deve permanecer extremamente próximo ao protótipo:

* Cards pequenos empilhados verticalmente.
* Muito espaço em branco.
* Visual minimalista.
* Bordas arredondadas.
* Sem excesso de informações.
* Hierarquia visual limpa.
* Sensação de aplicativo educacional moderno e amigável.

# Expo Router Navigation

## Arquivo da Rota

Esta tela deve ser criada em:

```text
app/home.tsx
```

---

## Navegação

Utilizar Expo Router.

Importar:

```tsx
import { router } from "expo-router";
```

---

## Acesso à Home

O usuário deve ser redirecionado para esta tela após:

```text
Login bem-sucedido
```

Exemplo:

```tsx
router.push("/home");
```

---

## Avatar do Usuário

Ao clicar no avatar:

```tsx
router.push("/profile");
```

Caso a tela de perfil não exista ainda, apenas criar um placeholder para futura implementação.

---

## Barra de Pesquisa

O campo de pesquisa deve permitir filtrar:

* Cursos
* Mentores
* Tópicos

Inicialmente pode conter apenas a interface visual, sem necessidade de busca funcional.

---

## Cards de Estatísticas

Os valores devem ser dinâmicos e preparados para futura integração com API.

Exemplo:

```tsx
const stats = {
  completedCourses: 8,
  studyHours: 47,
  achievements: 12,
};
```

---

## Seção Continue Aprendendo

Os cursos exibidos devem ser renderizados através de uma lista.

Exemplo:

```tsx
const courses = [
  {
    id: 1,
    title: "React Native",
    progress: 70,
  },
];
```

---

## Botão Continuar Curso

Ao clicar:

```tsx
router.push(`/course/${id}`);
```

Caso a rota ainda não exista, deixar preparada para futura implementação.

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

## Observação

Para atender aos requisitos da atividade, a Home pode inicialmente exibir apenas:

```tsx
<Text>Bem-vindo à Home</Text>
```

Porém, a implementação final deve seguir o layout definido no protótipo, contendo:

* Header
* Avatar
* Barra de pesquisa
* Cards de estatísticas
* Seção Continue Aprendendo

A navegação para esta tela deve estar totalmente funcional a partir da tela de Login.
