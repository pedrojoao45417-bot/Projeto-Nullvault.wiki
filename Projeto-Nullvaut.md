# Bem-vindo à Wiki do Nullvaut

O Nullvaut é um gerenciador de senhas para Windows que funciona via terminal. As senhas salvas ficam em um cofre protegido com criptografia de 256 bits.

## Primeiros passos

1. Abra a seção Releases do repositório e baixe o arquivo `.exe` em Assets.
2. Execute o programa e crie a senha mestra do seu cofre.
3. No menu, digite 1 para cadastrar uma senha. Para consultar uma senha salva, digite 2 e informe o nome do item.

## Próximos passos

O Nullvaut será desenvolvido em pequenas rodadas semanais. Em cada rodada, vamos escolher um comportamento do programa, entender o trecho de código responsável por ele e testar uma melhoria com um cofre de demonstração. A ordem abaixo começa pelo acesso ao cofre, passa pela recuperação dos dados e chega à distribuição em outros sistemas.

 1. Aplicar a mesma regra de senha mestra na criação e na troca

A troca da senha mestra já exige pelo menos 12 caracteres. O primeiro ajuste será aplicar esse mesmo mínimo ao criar um cofre. Vamos testar a rejeição de uma senha curta, a aceitação de uma senha que cumpra a regra e a abertura de um cofre antigo com a senha original para permitir a troca.

 2. Revisar as cópias de segurança e a recuperação do cofre

Vamos definir quando uma cópia de segurança deve ser criada, como restaurá-la e o que acontece com as cópias anteriores quando a senha mestra muda. Os testes vão cobrir a restauração de uma cópia válida e uma gravação interrompida, verificando se ainda é possível recuperar os itens salvos.

 3. Melhorar as mensagens quando o cofre falha ao abrir

Vamos revisar o que o programa informa quando o arquivo está incompleto, quando falta permissão para acessá-lo ou quando o cofre falha na verificação. Cada cenário será testado separadamente para que a mensagem ajude a pessoa a entender o que pode fazer em seguida.

 4. Dar mais controle ao cadastrar e consultar senhas

Vamos revisar duas ações do menu em rodadas separadas. A primeira é pedir confirmação antes de substituir um item que já tem o mesmo nome. A segunda é tornar explícito o momento em que uma senha salva será exibida no terminal. Os testes vão cobrir a confirmação e o cancelamento de cada ação.

 5. Preparar versões para Linux e macOS

O plano é empacotar o Nullvaut em um ambiente de cada sistema e testar o executável gerado antes de anexá-lo a uma release. O teste básico inclui criar um cofre, cadastrar um item, fechar o programa, reabrir o cofre e consultar a senha salva. A documentação de cada versão vai indicar o arquivo certo para baixar e como configurar as listas de palavras para gerar frases.

 Como acompanhar as mudanças

As notas de cada release vão registrar o que mudou, como a mudança foi testada e se há algum passo para quem já usa o Nullvaut. Para relatar um problema, descreva o sistema usado, a versão do programa e o que aconteceu, usando dados fictícios no exemplo.