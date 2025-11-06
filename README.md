# Sistema-de-CEP
🏠 Projeto: Consulta de Endereço via CEP em C#
📋 Descrição

Este projeto é um exemplo prático em C# (.NET) que demonstra como consumir uma API REST usando a classe HttpClient.
Ele acessa a API pública ViaCEP
 e retorna informações detalhadas de um endereço (logradouro, bairro, cidade, UF etc.) com base em um CEP informado pelo usuário.

🚀 Funcionalidades

Solicita um CEP ao usuário.

Realiza requisição HTTP GET para a API ViaCEP.

Converte a resposta JSON em um objeto C# (Endereco) usando System.Text.Json.

Exibe o endereço formatado no console.

Inclui tratamento de erros para CEPs inválidos ou falhas de conexão.
