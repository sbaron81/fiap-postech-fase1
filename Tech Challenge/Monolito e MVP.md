# Analise código monolito e MVP

## Analise o código e identifique por que ele é considerado um "monolito". 

O código é considerado monolito pois foi desenvolvido em um arquivo (app.py), ou seja, toda a lógica do projeto está implementada junta, não sendo possível subir os serviços separadamente, como por exemplo o de listar e atualizar as flags.

## Discuta as vantagens e desvantagens dessa abordagem para um MVP.

- Vantagens

A abordagem MVP (Minimum Viable Product) foca no desenvolvimento das funcionalidades essenciais, entregando um produto mais rápido para permitir testar/validar o produto, não precisando esperar até o final do desenvolvimento completo do produto para testar os sistema.
O sistema pode ser mais simples, não necessitando da complexidade de chamadas distribuidas entre os serviços. 
Como só tem partes ou só o essencial rodando, o custo também fica menor, tanto no desenvolvido como de infraestrutura.

- Desvantagens

Para ganhar agilidade, o desenvolvido na abordagem MVP é feita em um monolito. Se o sistema crescer e não houver a migração para microserviço, ele pode se tornar difícil de entender e manter. 
Todo o sistema poderá ser afetado se uma pequena parte do código falhar. Além disso para aumentar os recursos precisa ser feito para a aplicação inteira, mesmo que apenas uma função precise de mais recursos.
