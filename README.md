# Oscar Filme API

API desenvolvida em .NET (C#) para gerenciamento de indicados ao Oscar. 
Projeto da disciplina de Sistemas Distribuídos e Mobile - Centro Universitário UNA.

## O que acontece com a lista de filmes se derrubar o servidor e subir novamente?
Como o projeto utiliza o **Entity Framework In-Memory**, todos os dados cadastrados ficam armazenados apenas na memória RAM (volátil) em que o processo da aplicação está sendo executado. 

Se o servidor for derrubado (stop na aplicação), o processo é encerrado e a memória é liberada. Ao subir o servidor novamente, o banco de dados recomeça completamente vazio. É uma ótima abordagem para testes e desenvolvimento rápido, mas não possui persistência permanente.
