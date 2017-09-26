Defeitos de Requisitos
-Ambiguidade: Nas especificações de casos de uso CSU01 – Inserir Dinheiro, no sumário é indicado que só pode ser inserido um único tipo de papel-moeda, gerando assim um erro na especificação CSU03 – Solicitar Troco, já que o cliente irá inserir apenas um tipo de moeda, no caso o valor da passagem, o sistema não tem a necessidade de retornar o troco. Nível: Médio.
-Omissão: Quando a máquina não possuir dinheiro para efetuar o troco ao cliente. Nível: Médio.

-Fato incorreto: Na especificação CSU02 – Solicitar Bilhete, no passo 2 do fluxo principal é indicado que o sistema verifica o saldo e já emite o bilhete para o usuário mesmo com o saldo negativo, como indica no Fluxo de Exceção. Nível: Médio.

-Inconsistência: No diagrama de Classes de interação 2.2, a interface não está passando como parâmetros o tipo do atributo solicitarTroco, já que é especificado que só é retornado do tipo papel-moeda assim como inserirDinheiro. Nível: Baixo
-Informação estranha: Em nenhum momento é especificado o que é saldo atual, se é por exemplo o saldo do usuário ou do saldo disponível pela máquina. Nível: Baixo
-Omissão: Na especificação não mostra quantas passagens o usuário pode comprar de uma vez. Nível: Baixo.
- Fato Incorreto: A máquina deveria retornar o troco automaticamente do cliente se ele inserir um valor maior, do que é cobrado pelo ticket, ao invés do cliente ter que cobrar por ele.
