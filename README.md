# Atividade: Criando Componentes com Props

**Prof.: Rodrigo Flexa**  
**UC: Desenvolvimento de Sistemas**

## Descrição

Esta atividade prática demonstra o uso de componentes React com props, incluindo:
- Componentes funcionais
- Passagem de props
- Desestruturação
- Valores padrão
- Renderização condicional
- Mapeamento de arrays

## Exercícios Implementados

### Exercício 1: Componente de Saudação Simples
- **Componente:** `Saudacao`
- **Props:** `nome`
- **Funcionalidade:** Exibe uma saudação personalizada

### Exercício 2: Componente de Cartão de Usuário
- **Componente:** `CartaoUsuario`
- **Props:** `nome`, `email`, `cargo`
- **Funcionalidade:** Exibe informações de usuário em um cartão estilizado

### Exercício 3: Componente de Lista com Props de Array
- **Componente:** `ListaDeTarefas`
- **Props:** `tarefas` (array de strings)
- **Funcionalidade:** Renderiza uma lista de tarefas usando map()

### Exercício 4: Componente de Alerta Condicional
- **Componente:** `Alerta`
- **Props:** `mensagem`, `ehErro`
- **Funcionalidade:** Renderiza alertas com estilos diferentes baseados em uma prop booleana

### Exercício 5: Componente com Props Default
- **Componente:** `Perfil`
- **Props:** `nome`, `idade`
- **Funcionalidade:** Demonstra o uso de valores padrão com desestruturação

## Como Executar

1. **Instalar dependências:**
   ```bash
   npm install
   ```

2. **Executar o projeto:**
   ```bash
   npm start
   ```

3. **Acessar no navegador:**
   Abra [http://localhost:3000](http://localhost:3000) para visualizar a aplicação.

## Estrutura do Projeto

```
src/
├── components/
│   ├── Saudacao.js
│   ├── CartaoUsuario.js
│   ├── ListaDeTarefas.js
│   ├── Alerta.js
│   └── Perfil.js
├── App.js
├── App.css
└── index.js
```

## Tecnologias Utilizadas

- React 18.2.0
- React DOM 18.2.0
- React Scripts 5.0.1

## Funcionalidades Demonstradas

- ✅ Criação de componentes funcionais
- ✅ Uso de props com desestruturação
- ✅ Valores padrão para props
- ✅ Renderização condicional
- ✅ Mapeamento de arrays
- ✅ Estilização com CSS inline e arquivos CSS
- ✅ Layout responsivo
