# Estudo Dirigido: Como LLMs podem promover o aprendizado e o desenvolvimento de aplicações Ruby?
**Autor:** Vítor Matos Guimarães 

## Introdução
Este relatório apresenta a resolução dos exercícios propostos no Homework 01, com um foco analítico sobre o processo de desenvolvimento e aprendizado da linguagem Ruby, auxiliado por Modelos de Linguagem de Grande Escala (LLMs). As soluções presentes neste repositório são a versão original da solução dos exercícios, antes de utilizar LLMs para a sua melhoria. Este arquivo contém analises e possíveis melhorias para as soluções.

---

## Parte 01: Funções com Strings
### Exercício 1.a: Verificador de Palíndromos
#### 1. Resolução Final
```ruby
def palindrome?(string)
  string.gsub(/\W/, '').downcase == string.gsub(/\W/, '').reverse.downcase
end
```
#### 2. Explicação do Algoritmo
O algoritmo resolve o problema de forma declarativa e funcional, aproveitando o encadeamento de métodos do Ruby. A lógica central é a **normalização** da string antes da comparação. Isso ocorre em duas etapas aplicadas à string original e à sua versão invertida: primeiro, `.gsub(/\W/, '')` utiliza uma expressão regular para substituir (`gsub`) qualquer caractere que não seja uma palavra (`\W`) por uma string vazia. Em seguida, `.downcase` converte toda a string para minúsculas. Finalmente, o operador `==` compara a string normalizada com sua versão normalizada e invertida (usando `.reverse`), retornando `true` ou `false`.

#### 3. Implementações Alternativas
##### Alternativa A: Abordagem Imperativa com Dois Ponteiros
Esta abordagem recria a lógica de verificação manualmente, sem usar o método `.reverse`, o que é comum em linguagens de mais baixo nível.
```ruby
def palindrome_imperative?(string)
  processed_string = string.downcase.gsub(/\W/, '')
  left = 0
  right = processed_string.length - 1
  while left < right
    return false if processed_string[left] != processed_string[right]
    left += 1
    right -= 1
  end
  true
end
```
- **Vantagens:** Potencialmente mais eficiente em uso de memória, pois não aloca uma nova string invertida para a comparação.
- **Desvantagens:** Código mais verboso, complexo e menos idiomático em Ruby. A gestão manual de índices (`left`, `right`) aumenta a chance de erros.

### Exercício 1.b: Contador de Palavras
#### 1. Resolução Final
```ruby
def count_words(string)
  hash_out = Hash.new(0)
  string.downcase.scan(/\w+/).each do |word|
    hash_out[word] += 1
  end
  hash_out
end
```
#### 2. Explicação do Algoritmo
A solução utiliza um `Hash`, que é a estrutura de dados ideal para mapear chaves (palavras) a valores (contagens). A inicialização com `Hash.new(0)` é um truque idiomático em Ruby que define `0` como o valor padrão para qualquer chave que ainda não exista, evitando a necessidade de verificar se a chave é `nil` antes de incrementar. O método `.scan(/\w+/)` retorna um array com todas as sequências de caracteres de palavra (`\w+`) encontradas na string (já em minúsculas), e o iterador `.each` percorre esse array para popular o hash.

#### 3. Implementações Alternativas
##### Alternativa A: Abordagem Funcional com `each_with_object`
Uma forma mais funcional de construir o hash, eliminando a inicialização e o retorno explícito.
```ruby
def count_words_refactored(string)
  string.downcase.scan(/\w+/).each_with_object(Hash.new(0)) do |word, counts|
    counts[word] += 1
  end
end
```
- **Vantagens:** Mais conciso e expressivo. Deixa clara a intenção de transformar uma coleção em um único objeto (o hash), que é o propósito do método.
- **Desvantagens:** A diferença é principalmente estilística; para iniciantes, a versão com `.each` pode ser marginalmente mais explícita.

---

## Parte 02: Rock-Paper-Scissors
### Exercício 2.a: Vencedor do Jogo
#### 1. Resolução Final
```ruby
class WrongNumberOfPlayersError < StandardError ; end
class NoSuchStrategyError < StandardError ; end

def rps_game_winner(game)
  raise WrongNumberOfPlayersError unless game.length == 2
  case game[0][1]
  when "R"
    case game[1][1]
    when "R"
      game[0]
    when "P"
      game[1]
    when "S"
      game[0]
    else
      raise NoSuchStrategyError
    end
  when "P"
    case game[1][1]
    when "R"
      game[0]
    when "P"
      game[0]
    when "S"
      game[1]
    else
      raise NoSuchStrategyError
    end
  when "S"
    case game[1][1]
    when "R"
      game[1]
    when "P"
      game[0]
    when "S"
      game[0]
    else
      raise NoSuchStrategyError
    end
  else
    raise NoSuchStrategyError
  end
end
```
#### 2. Explicação do Algoritmo
A solução original utiliza estruturas `case` aninhadas para cobrir todas as 9 combinações de jogadas possíveis. Ela também demonstra o uso de classes de exceção customizadas (`WrongNumberOfPlayersError`, `NoSuchStrategyError`), que herdam de `StandardError`. Isso permite um tratamento de erro mais específico e semântico, onde diferentes tipos de falha podem ser capturados e tratados de formas distintas pelo código que chama a função.

#### 3. Implementações Alternativas
##### Alternativa A: Lógica baseada em Hash
Esta alternativa extrai as regras do jogo para uma estrutura de dados, simplificando a lógica de decisão.
```ruby
def rps_game_winner_refactored(game)
  # ... validações ...
  p1_move, p2_move = game[0][1].upcase, game[1][1].upcase
  return game[0] if p1_move == p2_move
  
  win_rules = { 'R' => 'S', 'P' => 'R', 'S' => 'P' }
  win_rules[p1_move] == p2_move ? game[0] : game[1]
end
```
- **Vantagens:** Drasticamente mais limpo, legível e extensível. Separar os dados (as regras do jogo) da lógica (a comparação) é uma excelente prática de design que reduz a complexidade ciclomática.
- **Desvantagens:** Nenhuma. É uma melhoria objetiva em relação à versão com `case`.

### Exercício 2.b: Vencedor do Torneio
#### 1. Resolução Final
```ruby
def rps_tournament_winner(tournament)
  if tournament[0][1].is_a? String
    return rps_game_winner(tournament)
  end
  winner1 = rps_tournament_winner(tournament[0])
  winner2 = rps_tournament_winner(tournament[1])
  rps_game_winner([winner1, winner2])
end
```
#### 2. Explicação do Algoritmo
A solução para o torneio utiliza **recursão**, uma técnica onde uma função chama a si mesma. O **caso base** (a condição de parada) é quando o input é um único jogo, identificado pela verificação `tournament[0][1].is_a? String`. O **passo recursivo** divide o problema em subproblemas menores: ele resolve o vencedor do primeiro sub-torneio (`tournament[0]`) e do segundo (`tournament[1]`) chamando a si mesmo. Em seguida, combina os resultados, encontrando o vencedor entre os dois campeões parciais.

#### 3. Implementações Alternativas
##### Alternativa A: Solução Iterativa com um Loop
Uma abordagem não-recursiva que processa o torneio rodada por rodada, de dentro para fora.
```ruby
def rps_tournament_winner_iterative(tournament)
  current_round = tournament
  while current_round[0][0].is_a?(Array)
    current_round = current_round.map { |game| rps_tournament_winner(game) }
  end
  rps_game_winner([current_round[0], current_round[1]])
end
```
- **Vantagens:** Evita o risco de "estouro de pilha" (Stack Overflow) em torneios com uma profundidade muito grande, pois não consome a pilha de chamadas.
- **Desvantagens:** A lógica pode ser menos intuitiva para estruturas em árvore. A versão recursiva geralmente espelha a natureza do problema de forma mais elegante e direta.

---

## Parte 03: Agrupamento de Anagramas
#### 1. Resolução Final
```ruby
def combine_anagrams(words)
  end_arr = []
  while words.length > 0
    anagrams = [words.shift]
    words.each do |word|
      if anagrams[0].downcase.chars.sort.join == word.downcase.chars.sort.join
        anagrams.push(words.delete(word))
      end
    end
    end_arr.push(anagrams)
  end
  end_arr
end


```
#### 2. Explicação do Algoritmo
A solução imperativa itera sobre a lista de palavras, usando a primeira como base para um novo grupo de anagramas. Para cada palavra restante, ela verifica se é um anagrama da base, comparando suas formas canônicas (letras ordenadas). O método é **destrutivo**, pois modifica a lista original com `shift` (remove o primeiro elemento) e `delete` (remove elementos no meio da lista), sendo este último particularmente ineficiente dentro de um loop, resultando em uma complexidade de tempo próxima de O(n²).

#### 3. Implementações Alternativas
##### Alternativa A: Abordagem Funcional com `group_by`
A forma idiomática e eficiente de resolver este problema em Ruby. A chave é criar uma "assinatura" canônica para cada palavra (suas letras ordenadas).
```ruby
def combine_anagrams_refactored(words)
  words.group_by { |word| word.downcase.chars.sort }.values
end
```
- **Vantagens:** Extremamente conciso, legível, eficiente (complexidade de O(n log n) devido à ordenação) e não causa efeitos colaterais (não modifica o array de entrada).
- **Desvantagens:** Nenhuma. É a solução canônica para este problema em Ruby, demonstrando o poder dos métodos do módulo `Enumerable`.

---

## Parte 04: Programação Orientada a Objetos Básica
### Exercício 4.a: Classe Dessert
#### 1. Resolução Final
```ruby
class Dessert
  attr_accessor :name, :calories
  def initialize(name, calories)
    @name = name
    @calories = calories
  end

  def healthy?
    calories < 200 ? true : false
  end

  def delicious?
    true
  end
end
```
#### 2. Explicação da Estrutura
A classe `Dessert` define um modelo para objetos de sobremesa. `attr_accessor :name, :calories` é um atalho de metaprogramação do Ruby que cria automaticamente os métodos getter (`name`, `calories`) e setter (`name=`, `calories=`) para as variáveis de instância `@name` e `@calories`. O método `initialize` é o construtor, chamado quando um novo objeto é criado (`Dessert.new`). Os métodos de instância `healthy?` e `delicious?` definem comportamentos para os objetos dessa classe.

#### 3. Implementações Alternativas
##### Alternativa A: Simplificar Retornos Booleanos
A expressão `calories < 200` já avalia para `true` ou `false`, tornando o operador ternário no método `healthy?` redundante.
```ruby
# Dentro da classe Dessert
def healthy?
  calories < 200
end
```
- **Vantagens:** Mais limpo, conciso e segue a convenção padrão em Ruby para métodos que retornam booleanos.
- **Desvantagens:** Nenhuma. É uma melhoria direta.

### Exercício 4.b: Classe JellyBean
#### 1. Resolução Final
```ruby
class JellyBean < Dessert
  attr_accessor :flavor
  def initialize(name, calories, flavor)
    super(name, calories)
    @flavor = flavor
  end

  def delicious?
    flavor != "black licorice"
  end
end
```
#### 2. Explicação da Estrutura
A classe `JellyBean` demonstra **herança**, utilizando o operador `<` para herdar todos os comportamentos e atributos da classe `Dessert`. Dentro do seu próprio construtor, `super(name, calories)` chama o construtor da classe pai (`Dessert#initialize`) para evitar a duplicação de lógica. A classe também demonstra a **sobrescrita de método** (polimorfismo), fornecendo uma implementação especializada do método `delicious?` que depende do sabor, enquanto ainda herda o método `healthy?` inalterado.

#### 3. Implementações Alternativas
Não há uma implementação alternativa estruturalmente diferente que seja melhor para este exercício, pois ele foi projetado para ensinar os conceitos de herança e polimorfismo de forma direta. A principal melhoria seria garantir que a classe `JellyBean` se beneficie das boas práticas aplicadas à sua classe pai, como a simplificação de retornos booleanos.

---

## Parte 05: Metaprogramação - `attr_accessor_with_history`
#### 1. Resolução Final
```ruby
class Class
  def attr_accessor_with_history(attr_name)
    attr_name = attr_name.to_s # make sure it's a string
    attr_reader attr_name # create the attribute's getter
    attr_reader attr_name+"_history" # create bar_history getter
    class_eval %Q{
      def #{attr_name}=(value)
        @#{attr_name}_history ||= [nil]
        @#{attr_name}_history << value
        @#{attr_name} = value
      end
    }
  end
end
```
#### 2. Explicação da Técnica
Esta solução usa **metaprogramação** para adicionar um método à própria classe `Class`. Como todas as classes em Ruby são instâncias da classe `Class`, isso torna o método `attr_accessor_with_history` disponível como um método de classe para qualquer classe. O núcleo é `class_eval`, que executa uma string de código no contexto da classe que o chamou. A string é construída dinamicamente para definir um método setter que, além de atribuir o valor, inicializa (usando o operador `||=`, "ou-igual") e adiciona o valor a um array de histórico.

#### 3. Implementações Alternativas
##### Alternativa A: Usando `define_method`
Uma abordagem de metaprogramação considerada mais segura e limpa, que utiliza um bloco em vez de uma string.
```ruby
class Class
  def attr_accessor_with_history_v2(attr_name)
    attr_reader attr_name, "#{attr_name}_history"
    define_method("#{attr_name}=") do |value|
      history = instance_variable_get("@#{attr_name}_history") || [nil]
      instance_variable_set("@#{attr_name}_history", history << value)
      instance_variable_set("@#{attr_name}", value)
    end
  end
end
```
- **Vantagens:** Mais seguro, pois trabalha com blocos Ruby que têm escopo léxico claro (closures), ao contrário de strings que são mais difíceis de depurar e podem ser vulneráveis a injeção de código.
- **Desvantagens:** Pode ser um pouco mais verboso, exigindo o uso de `instance_variable_get/set` para manipular variáveis de instância de forma segura dentro do bloco.

---

## Parte 06: Metaprogramação e Open Classes
### Exercício 6.a, 6.b, 6.c
#### 1. Resolução Final
A solução original envolve abrir as classes `Numeric`, `String` e o módulo `Enumerable` para adicionar novos métodos (monkey patching).
```ruby
# metaprogramming to the rescue!

class Numeric#a
  @@currencies = {'yen' => 0.013, 'euro' => 1.292, 'rupee' => 0.019, 'dollar' => 1}

  def method_missing(method_id, *args, &block)  # capture all args in case have to call super
    singular_currency = method_id.to_s.gsub( /s$/, '')
    if @@currencies.has_key?(singular_currency)
      self * @@currencies[singular_currency]
    else
      super
    end
  end

  def in(currency)
    singular_currency = currency.to_s.gsub( /s$/, '')
    if @@currencies.has_key?(singular_currency)
      self / @@currencies[singular_currency]
    else
      super
    end
  end
end

class String#b
  def palindrome?
    self.gsub(/\W/, '').downcase == self.gsub(/\W/, '').reverse.downcase
  end
end

module Enumerable#c
  def palindrome?
    self.to_a == self.to_a.reverse
  end
end
```
#### 2. Explicação da Estrutura
A técnica de **Open Classes** (conhecida como "monkey patching") é uma característica poderosa e perigosa do Ruby. Ela permite que qualquer classe ou módulo existente seja reaberto e modificado em tempo de execução. Para `Numeric`, `method_missing` é usado para capturar chamadas a métodos inexistentes (como `.dollars`) e executar a lógica de conversão. Para `String` e `Enumerable`, novos métodos são adicionados diretamente, ficando globalmente disponíveis.

#### 3. Implementações Alternativas
##### Alternativa A: Utilizar Refinements
Refinements são a abordagem moderna e segura para estender classes nativas, evitando os efeitos colaterais globais do monkey patching.
```ruby
module CurrencyExtensions
  refine Numeric do
    # ... lógica de conversão aqui ...
  end
end

# A funcionalidade só estará ativa dentro desta classe/módulo:
class MySafeCalculator
  using CurrencyExtensions
  
  def calculate
    5.dollars.in(:euros)
  end
end
```
- **Vantagens:** Muito mais seguro para projetos grandes, pois limita o escopo das modificações a arquivos ou módulos específicos onde são ativados com a palavra-chave `using`, evitando conflitos com outras bibliotecas.
- **Desvantagens:** Adiciona um pouco de complexidade (a necessidade de usar `refine` e `using`). Para scripts pequenos e isolados, o monkey patching pode ser mais simples e direto.

---

## Análise Final: Tempo, Esforço e Feedback
A resolução original dos exercícios foi uma tarefa direta, uma vez que as instruções do trabalho guiavam claramente para as estruturas e métodos a serem utilizados em Ruby. A principal contribuição do uso de LLMs manifestou-se na fase de análise e exploração do código. A ferramenta foi utilizada para gerar as implementações alternativas, como as abordagens imperativas ou funcionais, e para formatar a estrutura deste relatório. A experiência demonstrou que, embora a resolução inicial dos problemas possa ser alcançada sem auxílio, a LLM se torna um recurso valioso para aprofundar o conhecimento, permitindo visualizar rapidamente diferentes paradigmas e identificar pontos de melhoria no código, acelerando o ciclo de aprendizado e refatoração.