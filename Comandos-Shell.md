## Comandos

[``whatis``](#whatis)
[``tr``](#tr) 
[``ls``](#ls)
[``ps``](#ps)
[``pipe``](#pipe)
[``more``](#more)
[``less``](#less)
[``grep``](#grep)
[``mkdir``](#mkdir)
[``touch``](#touch)
[``echo``](#echo)
[``rm``](#rm)
[``sleep``](#sleep)
[``cat``](#cat)
[``tail``](#tail)
[``head``](#head)
[``wc``](#wc)
[``sort``](#sort)
[``uniq``](#uniq)
[``cut``](#cut)
[``diff``](#diff)
[``sed``](#sed)
[``find``](#find)
[``seq``](#seq)
[``expr``](#expr)
[``date``](#date)

<br>


## whatis
```
whatis tr
```
Diz o que faz cada comando.




## tr
```
cat nome_do_arquivo | tr a e
```
Substitui o conteúdo de uma string/caracter ou ainda excluir caracteres. O ``tr`` é case sensitive. <br>
No exemplo esta substituindo a letra ``a`` pela letra ``e``.

#### parâmetros:
- ``tr -d aei``<br>
Deleta os caracteres ``aei``

- ``tr -s l``<br>
Comprime o caracter ``l``, quando ele esta repetido.<br>
Ex: ``echo "Shell script | tr -s l"`` ==> Output: ``Shel script``

- ``tr [:lower:] [:uppercase:]``<br>
Transforma todos os caracteres em maiúsculo.

#### exemplo de uso:
- ``tr a-z A-Z``<br>
Uppercase




## ls
```
ls
```
Lista arquivos.

#### parâmetros:

- ``-ltr``<br>
Ordena os arquivos/diretorios do mais antigo para o mais novo.

- ``-1``<br>
Mostra um arquivo/diretorio por linha, sem os detalhes.




## ps
```
ps
```
Mostra somente os processos do usuário atual e da sessão atual.

#### parâmetros:
- ``axu`` <br>
Mostra processos de todos os usuários e também aqueles processos que não estão, necessariamente, sendo executados naquele terminal.




## pipe

```
cat /etc/nome_do_arquivo | grep "abc"
```
O resultado do comando ``Cat`` será a entrada do comando ``grep``.




## more
```
cat /etc/nome_do_arquivo | more
```
Usado para leitura de arquivos que ocupem mais de uma tela. Quando toda a tela é ocupada, o more efetua uma pausa e permite que você pressione Enter ou espaço para continuar avançando no arquivo sendo visualizado.




## less
```
less nome_do_arquivo
```
Comando para leitura de arquivos que ocupem mais de uma tela. Quando toda a tela é ocupada, o less efetua uma pausa (semelhante ao more ) e permite que você pressione Seta para Cima e Seta para Baixo ou PgUP/PgDown para fazer o rolamento da página. Para sair do less pressione q.

#### exemplo de uso:
- ``/string_para_ser_pesquisada``<br>
A string será pesquisada no arquivo, de cima para baixo. Pressione ``n`` (next) para ir a próxima ocorrência ou ``N`` para voltar a ocorrência anterior.

- ``?string_para_ser_pesquisada``<br>
A string será pesquisada no arquivo, de baixo para cima. Use ``n/N`` para a próxima ocorrência.




## grep
```
cat /etc/nome_do_arquivo | grep "abc"
```
Procura por trechos de texto (strings) dentro de arquivos ou diretórios e retorna em quais arquivos a string foi encontrada.<br>
Por padrão a string é case sensitive.

#### parâmetros:
- ``-i`` <br>
Tira opção do case sensitive. (deixa o comando mais pesado)

- ``-c`` <br>
Conta quantas vezes a string aparece no arquivo.

- ``-v`` <br>
Não exibe as linhas que contém a string.

- ``-r`` <br>
Faz a pesquisa recursiva em todos os arquivos dentro de um diretório.

- ``-l`` <br>
Exibe somente os arquivos em que a string foi encontrada.

- ``-A3`` <br>
Exibe 3 linhas depois da ocorrência da string. (after)

- ``-B5`` <br>
Exibe 5 linhas antes da ocorrência da string. (before)

#### exemplo de uso:
- ``grep "asd" abc*``<br>
O ``*`` busca a string ``asd``em todos os arquivos que começam com ``abc``.

#### variações:

- ``egrep`` <br>
procura um padrão de texto, usando expressões regulares estendidas para executar a correspondência. Executar o egrep é equivalente a executar o grep com a opção -E.

- ``fgrep`` <br>
procura por cadeias de caracteres fixos em um arquivo ou arquivos. “Caractere fixo” significa que a string é interpretada literalmente. Não usa expressão regular.




## mkdir
```
mkdir nome_do_diretorio
```
Cria diretórios.

#### parâmetros:
- ``-p`` <br>
Cria toda a árvore de diretório.<br>
``mkdir \dir\dir\dir\arq``




## touch
```
touch nome_do_arquivo
```
Usado principalmente para criar arquivos vazios, além de alterar o registro de data e hora (timestamp) de arquivos ou pastas existentes.




## echo
```
echo "Texto exemplo"
```
Mostra texto na saída padrão seguido por uma nova linha.

#### parâmetros:
- ``-n`` <br>
Não quebra a linha.

- ``-e``<br>
Reconhece, por exemplo, ``\n`` e ``\t`` dentro da string e eles são processados não saída.

#### exemplo de uso:
- ``echo "(5 + 2) * 3" | bc`` ==> Output: ``21``<br>
O comando ``bc`` é usado para fazer contas.




## rm
```
rm nome_do_arquivo
```
Remove arquivos.

#### parâmetros:
- ``-r`` <br>
Remove recursivamente toda a árvore dentro do diretório.<br>
``rm -r dir\dir\arq``




## sleep
```
sleep 10
```
Forçar a espera de um certo período de tempo, em segundos, entre a execução de comandos.




## cat
```
cat /dir/arq
```
Lê dados de arquivos e exibe seu conteúdo.

#### parâmetros:
- ``-b`` <br>
Numera as linhas do arquivo que não estam em branco.

- ``-n`` <br>
Numera todas as linhas do arquivo.

- ``-A`` <br>
Mostra caracteres especiais. Ex: ``\n`` ``\t``

#### variações:

- ``tac`` <br>
A exibição do arquivo será do final para o começo.




## tail
```
tail dir\nome_do_arquivo
```
Mostra as ultimas 10 linhas do arquivo.

#### parâmetros:
- ``-n5`` <br>
Mostra as ultimas 5 linhas do arquivo. Pode omitir o ``n``.<br>
Ex: ``tail -5 nome_do_arquivo``

- ``-c12`` <br>
Mostra os ultimos 12 caracteres do arquivo.




## head
```
head dir\nome_do_arquivo
```
Mostra as primeiras 10 linhas do arquivo.

#### parâmetros:
- ``-n7`` <br>
Mostra as primeiras 7 linhas do arquivo. Pode omitir o ``n``.<br>
Ex: ``head -7 nome_do_arquivo``

- ``-c9`` <br>
Mostra os primeiros 9 caracteres do arquivo.




## wc
```
wc nome_do_arquivo
```

Usado para contar palavras (do inglês, word count) e, por extensão, contar bytes e linhas. A primeira coluna conta as linhas, a segunda coluna as palavras e a terceira os caracteres.

#### parâmetros:
- ``-l`` <br>
Mostra somente o número de linhas.

- ``-w`` <br>
Mostra somente o número de palavras.

- ``-m`` <br>
Mostra somente o número de caracteres.

- ``-c`` <br>
Mostra somente o número de bits.

- ``*`` <br>
Ex: ``wc aluno*``<br>
Faz a contagem em todos os arquivos que começam com a palavra ``aluno``.




## sort
```
sort nome_do_arquivo
```
 Ordena dados em um arquivo de texto. Permite classificar as linhas de um arquivo de texto de várias formas, como por exemplo alfabeticamente ou numericamente. Por padrão, ordena de acordo com os dados da primeira coluna de valores do arquivo.

#### parâmetros:
- ``-r`` <br>
Ordena ao contrário (reverse).

- ``-k2`` <br>
Ordena baseado no segundo campo. Por padrão é usado o caracter ``espaço`` para separar os campos.

- ``-t":"`` <br>
Altera o separador de campos e passa a ser ``:``.<br>
Ex: ``tail /etc/passwd | sort -k3 -t":"``

- ``-g`` <br>
Considera o campo como um número e ordena numericamente.




## uniq
```
uniq nome_do_arquivo
```
Mostra o conteúdo de arquivos, suprimindo linhas sequenciais repetidas.<br>
Precisa estar em sequência.<br>
Ex: ``sort nome_do_arquivo | uniq``

#### parâmetros:
- ``-u`` <br>
Exibe somente linhas que não se repetem.

- ``-d`` <br>
Exibe somente linhas que se repetiram.

- ``-c`` <br>
Conta o número de repetições.

#### exemplo de uso:
- ``sort nome_do_arquivo | uniq -c | sort``<br>
Vai ordenar baseado na quantidade de repetições.

- ``sort nome_do_arquivo | uniq -c | sort | head -n1``<br>
Exibe a maior repetição.





## cut
```
cat nome_do_arquivo | cut -d":" -f1
```

Lê o conteúdo de um ou mais arquivos, ou a saída de comandos, e apresenta como resultado uma coluna. O cut é ótimo para trabalhar com delimitadores entre os dados como “:” ou “;”.

#### parâmetros:
- ``-d":"`` <br>
Delimitador

- ``-f3`` <br>
Seleciona o campo (field) 3.

- ``-c5,7,10-`` <br>
Seleciona os caracteres 5, 7 e do 10 para frente.

#### exemplo de uso:
- ``cat /etc/passwd | cut -d":" -f1,3``<br>
Separa os campos por ``:`` e seleciona os campos 1 e 3.




## diff
```
diff nome_do_arquivo_1 nome_do_arquivo_2
```

Compara dois arquivos/diretórios e exibe suas diferenças.

#### parâmetros:
- ``-w`` <br>
Ignora a diferença ser um espaço em branco.

- ``-r`` <br>
Compara diretórios. (recursivo)




## sed
```
sed 'filtro/comando' nome_do_arquivo
```

Faz um filtro e transforma o conteúdo. Aceita expressão regular.

#### exemplo de uso:
- ``sed '1,3 d' nome_do_arquivo``<br>
Deleta da linha 1 ate a linha 3 e exibe o restante.

- ``sed '/Rafael/d' nome_do_arquivo``<br>
Procura a palavra ``Rafael`` e quando encontra, deleta a linha inteira.

- ``sed 's/Paulo/Joao/' nome_do_arquivo``<br>
Substitui a primeira string ``Paulo`` encontrada pela string ``Joao``.

- ``sed 's/Paulo/Joao/g' nome_do_arquivo``<br>
Substitui todas as string ``Paulo`` pela string ``Joao``.




## find

Procura por arquivos/diretórios na estrutura do sistema.

#### exemplo de uso:
- ``find ./ -name asd*``<br>
Procura no diretório atual o arquivo que inicie com o nome ``asd``.

- ``find ./ -name *abc*``<br>
Procura no diretório atual um arquivo que contenha o nome ``abc``.

- ``find ./ -user joao -name *qwe*``<br>
Procura no diretório atual tudo que pertence ao usuário ``joao`` e que contenha a string ``qwe`` no nome.

- ``find ./ -name *qwe* -exec ls -l {} \;``<br>
Depois que encontra os arquivos, o comando ``ls -l`` é executado e lançado dentro das ``{}``.




## seq
```
seq 10
```
Imprime uma sequência de números ordenados, começando do primeiro valor estipulado até o ultimo valor estipulado. Dica: Quando utilizarmos a opção –format, o argumento deve ser exatamente %e, %f ou %g.

#### exemplo de uso:
- ``seq 3 10``<br>
Exibe uma sequência de números ordenados do 3 ao 10.

- ``seq 6 5 44``<br>
Exibe uma sequência de 5 em 5, do 6 ao 44.




## expr
```
expr 5 + 2
```
Usado basicamente para fazer contas e condições. Na divisão não é exibido os números decimais. Na multiplacação usando o ``*`` é preciso protegê-lo com ``\*``.

#### exemplo de uso:
- ``expr 12 > 33``<br>




## date

Mostra data e hora do sistema.

#### exemplo de uso:
- ``date +%H:%M`` ==> Output: ``23:52``

#### formatos:

Formato | Significado
------  | --------
%%|	Símbolo literal %
%a|	Nome do dia da semana abreviado
%A|	Nome do dia da semana por extenso
%b|	Nome do dia do mês abreviado
%B|	Nome do dia do mês por extenso
%c|	Data e hora
%C|	Século
%d|	Dia do mês
%D|	Data- o mesmo que %m%d%y
%F|	Data completa – o mesmo que %Y-%m-%d
%H|	Hora (de 00 a 23)
%I|	Hora (de 01 a 12)
%j|	Dia do ano (de 001 a 366)
%m|	Mês (de 01 a 12)
%M|	Minuto (de 00 a 59)
%n|	Quebra de linha
%N|	Nanossegundos (de 000000000 a 999999999
%p|	AM ou PM (de acordo com o locale)
%P|	idem %p, mas em caixa baixa
%r|	Relógio de 12 horas (ex.: 02:52:36 PM
%R|	Relógio com hora e minuto de 24 horas
%s|	Segundos desde 01/01/1970 UTC
%S|	Segundo (de 00 a 60)
%t|	Tabulação
%T|	Hora – o mesmo que %H:%M:%S
%u|	Dia da semana (de 1 a 7); 1 é segunda-feira
%U|	Número da semana no ano
%w|	Dia da semana (de 0 a 6); 0 é domingo
%x|	Representação da data de acordo com o locale
%X|	Representação da hora de acordo com o locale
%y|	Dois últimos dígitos do ano
%Y|	Ano
%z|	Fuso horário numérico no formato hhmm
%:z|	Fuso horário numérico no formato hh:mm
%Z|	Abreviação alfabética do fuso horário
-- ----