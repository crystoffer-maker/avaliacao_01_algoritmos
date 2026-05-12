algoritmo "Cadastro de Funcionario"

var
  funcionarios: vetor[1..10,1..4] de caractere
  opcao: inteiro
  linha,coluna: inteiro
  nome: caractere
  encontrou: logico
  i: inteiro

inicio
  linha <- 1
  opcao <- 0

  enquanto opcao <> 4 faca

    escreval("1-Cadastrar")
    escreval("2-pesquisar")
    escreval("3-exibir")
    escreval("4_sair :(")

    leia(opcao)

    escolha opcao
      //opçao 1

      se linha <= 10 entao
        escreva("nome: ")
        leia(funcionarios[linha,1])
        escreva("cargo: ")
        leia(funcionarios[linha,2])
        escreva("salario: ")
        leia(funcionarios[linha,3])
        escreva("Data de admissao: ")
        escreval("Sair")
        leia(funcionarios[linha,4])
      senao
        escreval("limite maximo de funcionarios ")
      fimse
  fimescolha
  //opçao 2
  encontrou <- falso
  escreval("digite o nome: ")
  leia(nome)

  para coluna de 1 ate linha faca

    se funcionarios[coluna,1] = nome entao

      escreval("nome : ", funcionarios[coluna,1])
      escreval("cargo : ", funcionarios[coluna,2])

      encontrou <- verdadeiro
    fimse
  fimpara

  se encontrou = falso entao
    escreval("nenhum resulatado")
  fimse
  //opaçao 3
  se linha = 0 entao
    escreval("Nenhum funcionario cadastrado")
  senao

    para coluna de 1 ate linha faca
      escreval("nome: ", funcionarios[coluna,1])
      escreval("cargo: ", funcionarios[coluna,2])
      escreval("salario: ", funcionarios[coluna,3])
      escreval("data de admissao: ", funcionarios[coluna,4])

    fimse
  fimpara
  //opçao 4
  escreval("programa encerrado")
outrocaso
  escreval("programa cancelado")
fimescolha
fimenquanto
fimalgoritmo
