# Sorteador de Números

## Descrição

Um aplicativo web interativo para sortear números aleatórios dentro de um intervalo especificado. O programa permite que o usuário defina a quantidade de números a sortear e o intervalo (do número até o número), gerando uma lista de números aleatórios únicos.

## Funcionalidades

- **Sorteio Aleatório**: Gera números aleatórios dentro de um intervalo definido pelo usuário
- **Números Únicos**: Garante que não há números repetidos no resultado
- **Validação de Entrada**: Verifica se os dados inseridos estão corretos antes de realizar o sorteio
- **Interface Intuitiva**: Design moderno e responsivo com cores atraentes
- **Botão Reiniciar**: Limpa todos os campos e permite um novo sorteio

## Tecnologias Utilizadas

- **HTML5**: Estrutura da página
- **CSS3**: Estilização e layout responsivo com gradientes e animações
- **JavaScript**: Lógica de sorteio e manipulação do DOM

## Estrutura do Projeto

```
sorteador-numeros/
├── index.html      # Arquivo principal HTML
├── app.js          # Lógica JavaScript
├── style.css       # Estilos CSS
├── img/            # Pasta com imagens
│   ├── ia.png      # Imagem de astronauta
│   ├── code.png    # Imagem de fundo
│   └── Ruido.png   # Textura de ruído
└── README.md       # Este arquivo
```

## Como Usar

1. Abra o arquivo `index.html` no seu navegador
2. Preencha os campos:
   - **Quantidade de números**: Quantos números deseja sortear
   - **Do número**: Número inicial do intervalo
   - **Até o número**: Número final do intervalo
3. Clique em **Sortear** para gerar os números aleatórios
4. O resultado será exibido na tela
5. Clique em **Reiniciar** para limpar os campos e fazer um novo sorteio

## Validações

O programa verifica:
- Se o número inicial é menor que o número final
- Se a quantidade de números a sortear não excede o intervalo disponível

## Exemplos de Uso

- Sortear 5 números entre 1 e 100
- Sortear 10 números entre 50 e 150
- Gerar números para raffle ou bingo

## Autor

Desenvolvido como projeto de faculdade.

---

**Versão**: 1.0  
**Data de Criação**: Janeiro de 2026
