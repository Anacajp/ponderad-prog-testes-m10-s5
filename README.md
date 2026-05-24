# Atividade Ponderada de Programação: Testes
    Semana 05, Módulo 10, Inteli

## Teste 1:  Conversão de Temperatura (DotNet5-xUnit)

Este repositório contém um código simples que converte temperatura de Fahrenheit para Celsius: a classe estática ConversorTemperatura expõe o método FahrenheitParaCelsius que aplica a fórmula (temperatura − 32) / 1.8 e retorna o valor arredondado a duas casas decimais usando Math.Round.

Os testes são testes unitários escritos com xUnit: a classe de testes usa *Theory* + _InlineData_ para parametrizar casos, chama ConversorTemperatura.FahrenheitParaCelsius e verifica o resultado com Assert.Equal, ou seja, verifica a correção de maneira isolada.

O primeiro comando foi utilizado para instalar a versão 5.0 do .net e para baixar o script do  dotnet-install.sh. 

    wget https://dot.net/v1/dotnet-install.sh -O dotnet-install.sh
    
    bash ./dotnet-install.sh --channel 5.0


![comand_version1](img\comand_version1.png)


O segundo comando foi pra rodar os testes propriamente ditos.

    dotnet test Temperatura.Testes/Temperatura.Testes.sln

![comand_run_test1.png](img\comand_run_test1.png)


## Teste 2: Consulta de Crédito (DotNet5-Moq-xUnit-FluentAssertions)


Este repositório contém uma aplicação simples de consulta de crédito. A classe *AnaliseCredito* recebe um serviço externo por injeção de dependência e usa esse serviço para verificar a situação de um CPF. A partir do retorno da consulta, o código decide entre quatro resultados possíveis: CPF inválido quando retorna *null*, sem pendências quando a lista vem vazia, inadimplente quando existem pendências e erro de comunicação quando ocorre alguma exceção na chamada.


Os testes são unitários e usam xUnit, Moq e FluentAssertions. A classe de testes cria um mock de *IServicoConsultaCredito* para simular cenários sem depender de acesso real a serviços externos. 

Existem 4 testes, e cada um valida um comportamento: CPF inválido, erro de comunicação, CPF sem pendências e CPF inadimplente. 


O primeiro comando também foi para atualizar a versão do .net:

![comand_version2](img\comand_version2.png)

O segundo comando para rodar os testes propriamente ditos:

![comand_run_test2](img/comand_run_test2.png)

# Teste 3: Juros Compostos  (ASPNETCore5-REST_API-xUnit-SpecFlow-Swagger-Docker_JurosCompostos)

Este repositório contém uma API REST em ASP.NET Core 5 para cálculo de juros compostos. O fluxo principal fica na classe estática CalculoFinanceiro, que usa Math.Pow para calcular o valor final a partir do valor do empréstimo, número de meses e taxa mensal, enquanto o controller CalculoFinanceiroController valida os dados e retorna a resposta da simulação.

Os testes são de comportamento, escritos com SpecFlow + xUnit, e cobrem diferentes cenários de entrada e saída do cálculo. As regras ficam no arquivo CalculoJurosCompostos.feature e a implementação dos passos em CalculoJurosCompostosStepDefinition.cs, validando se o resultado calculado bate com o valor esperado.

O primeiro comando, assim como nos outros testes, foi executado para conseguir atualizar a versão para a 5.0:

![comand_version3](img/comand_version3.png)

O segundo comando foi pensado para executar os testes relacionados a esse código base:

![comand_run_test3](img/comand_run_test3.png)

Esses testes rodaram com erros de formato de resultado esperado. Aparecem diferenças pequenas como 409846,79 esperado contra 409846,7932313876 obtido. O valor correto, mas em formatos diferentes, e isso gera erros nos testes.

Exemplo: 

![error](img/error.png)
------

## Obs: 
Todos os primeiros comandos são relacionados a esse arquivo *dotnet-install.sh*: 
![dotnet-install](img/dotnet-install.png)


## Links:

https://github.com/Anacajp/DotNet5-xUnit

https://github.com/Anacajp/DotNet5-Moq-xUnit-FluentAssertions

https://github.com/Anacajp/ASPNETCore5-REST_API-xUnit-SpecFlow-Swagger-Docker_JurosCompostos

