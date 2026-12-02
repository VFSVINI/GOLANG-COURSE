# GOLANG-COURSE: primeiros passos em Go

Repositório de estudo da linguagem **Go**. Cada pasta numerada contém um programa pequeno (`main.go`) que acrescenta um conceito ao anterior, formando uma progressão curta pelos fundamentos: constantes, variáveis, tipos, tipos próprios, inspeção de tipo e arrays.

**Status:** em andamento. O repositório cobre a base da linguagem e segue em evolução.

---

## Como a progressão funciona

Os cinco programas partem do mesmo esqueleto e vão ganhando elementos. Dá para acompanhar o aprendizado comparando uma pasta com a seguinte.

| Pasta | Conceito principal | O que o programa faz |
|---|---|---|
| [`1/`](1/main.go) | Programa mínimo, constante e `println` | Declara a constante `a = "Hello, World"` e a imprime |
| [`2/`](2/main.go) | Tipos básicos, declaração curta e reatribuição | Declara `bool`, `int`, `string` e `float64` em um bloco `var`; dentro de `main`, cria `a := "X"` e reatribui `a = "Y"` |
| [`3/`](3/main.go) | Tipo próprio | Cria `type ID int` e uma variável `f ID = 1` |
| [`4/`](4/main.go) | Inspeção de tipo com `fmt` | Imprime o tipo de uma variável com `%T` |
| [`5/`](5/main.go) | Arrays e `range` | Preenche um array de 3 inteiros e o percorre mostrando índice e valor |

## Conceitos em detalhe

### Constantes e `println` (pasta 1)

```go
const a = "Hello, World"

func main() {
    println(a)
}
```

`const` define um valor que não muda. Todo programa executável em Go fica no pacote `main`, com a função `main` como ponto de entrada. O `println` é uma função embutida e escreve na saída de erro padrão. Nas pastas seguintes, o `fmt` assume a saída formatada.

### Bloco `var`, declaração curta e sombreamento (pasta 2)

```go
var (
    b bool    = true
    c int     = 23
    d string  = "PG"
    e float64 = 2025.2
)

func main() {
    a := "X" // STRING
    a = "Y"
    println(a)
}
```

- O bloco `var ( ... )` agrupa declarações no nível do pacote com tipo explícito.
- `:=` é a **declaração curta**: o compilador infere o tipo. Dentro de `main`, `a := "X"` cria uma variável nova que **sombreia** a constante `a` do pacote, e por isso é possível reatribuí-la.
- Variáveis de pacote não usadas são permitidas. Variáveis locais não usadas são erro de compilação em Go.

### Tipo próprio (pasta 3)

```go
type ID int
var f ID = 1
```

`ID` é um tipo novo, baseado em `int`. Embora tenham a mesma representação, `ID` e `int` são tipos diferentes, o que ajuda a evitar misturar valores de significados distintos.

### Verbos de formatação e inspeção de tipo (pasta 4)

```go
fmt.Printf("O Tipo de E é %T", e)
```

`%T` imprime o tipo da variável. Como `e = 2025.2`, o resultado é `float64`: literais decimais sem tipo explícito são `float64` por padrão.

### Arrays e `range` (pasta 5)

```go
var meuArray [3]int
meuArray[0] = 10
meuArray[1] = 20
meuArray[2] = 30

for i, v := range meuArray {
    fmt.Printf("O Valor do Índice é %d e o Valor é %d\n", i, v)
}
```

Arrays têm **tamanho fixo**, que faz parte do tipo (`[3]int`). Elementos não preenchidos recebem o **valor zero** do tipo. O `range` devolve o índice e o valor a cada volta.

## Como rodar

**Pré-requisito:** [Go](https://go.dev/dl/) instalado.

```bash
go run 1/main.go
go run 2/main.go
go run 3/main.go
go run 4/main.go
go run 5/main.go
```

Saídas esperadas:

| Pasta | Saída |
|---|---|
| 1 | `Hello, World` |
| 2 | `Y` |
| 3 | `1` |
| 4 | `O Tipo de E é float64` |
| 5 | `O Valor do Índice é 0 e o Valor é 10` (e as linhas dos índices 1 e 2, com 20 e 30) |

As pastas 1 a 3 usam `println`, que escreve na saída de erro. Se redirecionar a saída, use `2>&1`.

## Roteiro natural de continuação

Os próximos tópicos da linguagem, depois dos fundamentos acima: **slices**, **maps**, **funções** (inclusive com múltiplos retornos), **structs e métodos**, **interfaces**, **tratamento de erros** e **goroutines com canais**. Este último é o ponto em que Go mais se diferencia e é a base do pool de workers usado em outros projetos deste perfil, como o parser do [Vortex-Engine](https://github.com/VFSVINI/Vortex-Engine).
