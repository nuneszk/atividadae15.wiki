# Functions

## Função sem parametros

        // criação da minha função olaMundo()
    fun olaMundo() {
    println("ola mundo")
    }
### Resultado 

     Ola mundo

## Função passando parametros, fazer a junção da função com um texto.

    fun bemV(nome: String) {
    println("Bem Vindo " + nome)
    }

## Chamando variavel e mostrado resultado

        //chamar bemV() com parametro
    bemV("Edney")
        //Resultado
    Bem vindo Edney 

## Passando parametro e obtendo retorno, fazendo a soma de dois numeros inteiros.

    fun incrementos(x: Int): Int {
    return (x + 1)
    }

## Chamar a variavel 

    var result = soma2(20, 30) 
    println(result)

### Resultado

    50

## Passando parametro e obtendo retorno com divisão 

       //divide() dois numeros reais
    fun divide(nu1:Double,nu2:Double):Double{
    return(nu1/nu2)
    }

## Chamando variavel 
        //Resultado da divisão
    var div=divide(20.0,2.0)
    Println(div)

### Resultado

        10.0


# Resultado Geral

https://replit.com/@q-KaiqueKaique/ativ-15#main.kt