1. Diagrama de Caso de Uso

![](https://i.imgur.com/gQLoo4K.png)

2.Especificação de Caso de Uso  

Neste caso de uso será feito o gerenciamento do quadro de funcionários, o empregador vai colocar alguns dados simples, como: A função que ele está procurando, o estado que ele procura o empregado e a cidade. Estes dados vão ser filtrados e comparados no banco de dados. Após a pesquisa ser feita, os resultados compatíveis vão ser mostrados na tela.

2.1 Atores  

Empregador, Administrador e Funcionário
        
2.2 Pré-Condições    

Empregador, empregados e função precisam estar cadastrados no sistema para serem mostrados na lista.

2.3 Fluxo Principal

1. Empregador seleciona a opção "Procurar Empregado".
2. Sistema carrega tela "Procurar Empregado".
3. Empregador seleciona opção "Função" e seleciona a função que procura.
4. Empregador seleciona o estado em que mora.
5. Empregador digita a cidade em que mora.
6. Empregador seleciona o botão "Pesquisar".
7. Sistema apresenta lista de empregados encontrados com o filtro dado.
8. Empregador seleciona empregado.
9. Sistema apresenta informações de contato do empregador.
10. Empregador entra em contato com o empregado.
11. Empregador contrata empregado.

2.4 Fluxo Alternativos

Fluxo Alternativo (1): Empregador não cadastrado.
A) Empregador seleciona "Cadastrar Empregador".
B) Sistema carrega tela de cadastro.
C) Empregador preenche campos do cadastro.
D) Empregador seleciona "Salvar".
E) Sistema salva novo empregador.

Fluxo Alternativo (3): Função não cadastrada.
A) Administrador seleciona "Cadastrar Função".
B) Sistema carrega tela de cadastro.
C) Administrador preenche campos do cadastro.
D) Administrador seleciona "Salvar".
E) Sistema salva nova função.

Fluxo Alternativo (7): Empregado não cadastrado.
A) Empregado seleciona "Cadastrar Empregado".
B) Sistema carrega tela de cadastro.
C) Empregado preenche campos do cadastro.
D) Empregado seleciona "Salvar".
E) Sistema salva novo empregado.

2.5 Validações e Restrições

Só aparecerão na lista os empregados do mesmo estado e cidade e função selecionadas no combo box.

3. Protótipos de Telas

![](https://i.imgur.com/ey71dKl.jpg)