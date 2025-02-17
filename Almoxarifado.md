# Almoxarifado

![image](https://github.com/user-attachments/assets/6604c29b-e526-4b0f-8ba0-e87bfd5aedbf)

## Almoxarifado/Entrada de materiais

![image](https://github.com/user-attachments/assets/49b535da-2736-40dd-a98f-37a30962a773)

* Código: gerado automaticamente pelo sistema.
* Fornecedor entrada: centro de custo da empresa, caso tenha sido cadastrado no menu cadastro/cliente jurídico, selecionar.
* Empresa/obra/estoque: selecionar o almoxarifado que o material entrará na empresa, deve estar cadastrado as filiais obra no menu de cadastro.
* Tipo movimentação: selecionar o tipo de materiais será ingressado no sistema, materiais elétricos e não eletricos.
* Data entrada: automático.
* Número ordem de compra: informar caso o material tenha como comprado de algum fornecedor que não seja concessionária.
* Data ordem de compra e NF: informar caso seja preenchido o campo anterior.
* Observação: caso seja necessária alguma informação adicional na entrada dos produtos.
* Botão importar arquivo de produto: realizar a importação de produtos de forma massiva através de planilha Excel em formato xls. Clicar em salvar. Essa funcção pode ser automatizada para integração com qualquer outros sistemas.

![image](https://github.com/user-attachments/assets/eb679690-4ed1-47c3-b56c-3678e0583e9f)

Observação: caso seja necessário os materiais podem ser inseridos manualmente conforme destacado na imagem acima.

* Código SAP: inserir o código do material, o sistema busca a nome do produto;
* Nome do produto: é preenchido automaticamente pelo código ou pode ser utilizado como filtro por parte do nome do produto;
* CT e número de serie: caso o produto seja transformador ou medidor esses campos devem ser informados obrigatoriamente;
* Código do pedido: caso a origem dos produtos seja da concessionária e a mesma informem este número, deve ser informado neste campo;
* Unidade: automático;
* Quantidade: informar a quantidade de materiais entrantes;
* Valor unitário: o material deve possuir valor unitário cadastrado no menu cadastro/produto;
* Valor total: automático. 
* Clicar em + para inserir no GRID e depois de inserido e caso queira excluir, clicar no botão ao ladao para excluir a linha no GRID. 
* Clicar em salvar. 
* depois de salvar o usuário deverá clicar no botão "elaborado para finalizado" e confirmar, após isso os materiais estarão disponíveis no estoque para saídas gerais.
* É possivel imprimir a entrada para conferencia caso seja necessário.

![image](https://github.com/user-attachments/assets/be5f67ec-077e-41d9-8eb4-f02d202502a3)

Almoxarifado/SESMT

![image](https://github.com/user-attachments/assets/586b3a42-1c52-4a67-988d-74ec92188ae2)

Requisição de materiais

![image](https://github.com/user-attachments/assets/6ed9429d-c8cf-4cd3-b12a-5925124d6617)

* Código: automático;
* Empresa/obra/estoque: selecionar o almoxarifado onde o material está disponível (de acordo com a entrada);
* Data saída: automática;
* Usuário: logado no sistema, automático;
* Status: automático de acordo com o caminhamento da requisição pelas áreas;
* Tipo movimentação: selecionar EPI ou EPC ou ferramenta (neste formulário não elabora saída para materiais elétricos);
* Tipo pedido: selecionar primeira entrega, troca ou devolução, sendo que:
   1. Primeira entrega: funcionário está solicitando o equipamento pela primeira vez;
   2. Troca: funcionário solicitou a troca de equipamento que já está com ele, o sistema pergunta  , ou seja, caso o funcionário não devolva o equipamento anterior o gestor poderá gerar um vale para ele e enviar ao RH. Obs.: para ver o vale gerado acesse menu: financeiro/vale funcionário/detalhado ou parcelas/consultar;
   3. Devolução: funcionário solicitou a devolução do equipamento que já está com ele, o sistema pergunta  , ou seja, caso o funcionário não devolva o equipamento anterior o gestor poderá gerar um vale para ele e enviar ao RH. Obs.: para ver o vale gerado acesse menu: financeiro/vale funcionário/detalhado ou parcelas/consultar;

![image](https://github.com/user-attachments/assets/b0a5de0f-ac3d-4568-9b55-200c879e1f3a)

* Recebedor/responsável: selecionar o funcionário que será atendido com a saída dos equipamentos;
* Código SAP: inserir o código ou consultar pelo nome do equipamento;
* Nome produto: selecione o nome do equipamento pelo início, meio ou fim;
* Estado: selecionar novo (equipamento novo) ou reaproveitado (troca de equipamento) ou aferição (devolução do equipamento);
* Estoque atual: o sistema vai mostrar se existe saldo no estoque para saída do equipamento, caso o saldo seja inferior ao solicitado o sistema não permitirá a saída do equipamento solicitado;
* Unidade: automático;
* Quantidade: inserir a quantidade solicitada (atentar-se ao saldo). Clicar em  para inserir o item no GRID. Caso seja necessário clicar em   para excluir a linha inserida no GRID. Clicar em salvar.
*Status da requisição: elaborado, aberto, separado, atendido, finalizado e cancelado!
* Botão salvar: salva o registro no bando de dados (não retira o equipamento do estoque);
* Botão consultar: consulta saídas já registradas no banco de dados;
* Novo: elabora nova saída de equipamento;
* Imprimir: imprime a requisição gerada para assinatura do responsável pela utilização;
* Aberta: segundo status da requisição de saída;
* Atendido: só será habilitado após clicar em aberto, somente o pessoal com permissão de almoxarifado poderá atender uma requisição;
* Finalizado: somente ficará habilitado após ser atendido a requisição, total ou parcial, somente o pessoal com permissão de almoxarifado poderá finalizar uma requisição;
* Cancelar: só pode cancelar uma requisição se não estiver finalizada e somente o responsável do almoxarifado, caso esteja no status de elaborado somente o usuário que gerou poderá cancelar.
* Imprimir: após atendida a requisição deverá ser impresso uma via do documento para assinatura dos responsáveis pela entrega e da utilização dos materiais;

Almoxarifado/Elétrico

![image](https://github.com/user-attachments/assets/86fe0513-21d7-4a28-b9ad-687b41289464)

![image](https://github.com/user-attachments/assets/efa28103-a8fa-4db6-bbc4-dbf6475becf9)

* Código: automático;
* Empresa/obra/estoque: selecionar o almoxarifado onde está disponível os materiais.
* Veículo: informar a equipe/veiculo que irá retirar os materiais do almoxarifado.
* Usuário e data: automático.
* Número projeto/ordem: informar o número do projeto/OSE que utilizará os materiais, os projetos devem estar cadastrados no menu construção/controle de obras/consulta.
* Tipo obra: selecionar o tipo da obra particular ou manutenção ou construção ou máquina blindada ou emergencial ou comercial.
* Responsável utilização: selecionar quem será o responsável pela retirada dos materiais no almoxarifado.
* Status: automático.
“Os status são: elaborado, aberto, separado, atendido, finalizado e cancelado”.
* Observação: este campo deve é facultativo o preenchimento.
* Código SAP: inserir o código ou consultar pelo nome do equipamento;
* Nome produto: selecione o nome do equipamento pelo início, meio ou fim;
* Estado: selecionar novo (equipamento novo) ou reaproveitado (troca de equipamento) ou aferição (devolução do equipamento);
* Estoque atual: o sistema vai mostrar se existe saldo no estoque para saída do equipamento, caso o saldo seja inferior ao solicitado o sistema não permitirá a saída do equipamento solicitado;
* Unidade: automático;
* Quantidade: inserir a quantidade solicitada (atentar-se ao saldo). Clicar em + para inserir o item no GRID. Caso seja necessário clicar em lixeira  para excluir a linha inserida no GRID. 
* Clicar em salvar.
* Status da requisição: elaborado, aberto, separado, atendido, finalizado e cancelado!
* Botão salvar: salva o registro no banco de dados (não retira os materiais do estoque);
* Botão consultar: consulta saídas já registradas no banco de dados;
* Novo: elabora nova saída de material;
* Imprimir: imprime a requisição gerada para assinatura do responsável pela utilização dos materiais;
* Aberta: segundo status da requisição de saída;
* Atendido: só será habilitado após clicar em aberto, somente o pessoal com permissão de almoxarifado poderá atender uma requisição;
* Separado: o almoxarifado recebe a requisição, separa e em seguida entrega para a equipe, depois aguarda o retorno da equipe, ajusta o que for necessário e finaliza a requisição.
* Finalizado: somente ficará habilitado após ser separado e atendido a requisição, total ou parcial, somente o pessoal com permissão de almoxarifado poderá finalizar uma requisição.
* Cancelar: só pode cancelar uma requisição se não estiver finalizada e somente o responsável do almoxarifado, caso esteja no status de elaborado somente o usuário que gerou poderá cancelar.
* Imprimir: após atendida a requisição deverá ser impresso uma via do documento para assinatura dos responsáveis pela entrega e da utilização dos materiais;

Almoxarifado/eletrico/almoxarifado

![image](https://github.com/user-attachments/assets/9aca98e5-c2b7-46e9-98c6-4fab47e819e5)

* Consultar requisições abertas (requisição que o usuário elaborou e alterou o status para aberto), todas aparecerão nessa tela.
* O responsável pelo almoxarifado deverá clicar em   para abrir a requisição para analise e atendimento se for o caso, ou clicar em   para imprimir a requisição para assinatura dos responsáveis pela utilização.

![image](https://github.com/user-attachments/assets/d2dc089a-b3a5-47bf-ad5e-b0a42c5cccd7)

* O responsável pelo almoxarifado deve abrir a requisição e realizar os devidos tratamentos e separar os materiais. 
* Os materiais requisitados aparecerão no GRID, na coluna “solicitado” o responsável pelo almoxarifado vai confirmar as quantidades ou não, pode zerar as quantidades ou cancelar toda a requisição.
* Em caso de confirmação das quantidades solicitadas, clicar em “salvar” e depois em “separado”.

![image](https://github.com/user-attachments/assets/8ff33582-0aa2-4262-99ca-5f384ba38522)

Atendido

![image](https://github.com/user-attachments/assets/220a9522-c9c2-4961-a9d0-b4c6d56edb1b)

Finalizado

![image](https://github.com/user-attachments/assets/8da32b74-43c6-42e7-976a-7b057f09a6b5)

* Qtde serviço mobile: os materiais utilizados pelas equipes de campo são retornados para a requisição para comparar o que foi atendido com o utilizado, a deiferença deverá ser devolvida ao almoxarifado.
* Qtde não utilizada: é a diferença entre o atendido com o utilizado no mobile, se positivo a equipe tem de devolver para o almoxarifado.
* Retorno ao estoque: a qtede não utilizada é devolvida para o estoque ao clicar em finalizar a requisição.

Requisição impressa para assinatura do responsavel pela equipe

![image](https://github.com/user-attachments/assets/868849b4-ea01-4d3c-bd94-b9fe06147403)

![image](https://github.com/user-attachments/assets/2e583d6a-1f58-4551-8078-a08b21555c36)

* ABA anexo: pode ser inserido todos os documento relativos a saida dos materiais, inclusive a requisição assinada.
* Serviço mobile: todos os materiais utilizados pela equipe em campo são visualizados nessa ABA vinculado ou tipo de documento e localização da execução.

![image](https://github.com/user-attachments/assets/ac702a1f-69ac-406a-9983-09e106cb04a2)

* Ao clicar no menu estoque o sistema pede pelo menos um filtro (empresa), em seguida clicar em consultar, o sistema abrirá um mapa de entradas e saídas.
* No GRID o usuário verá a primeira coluna “código” que é o código da requisição, clicando em cima o sistema te redireciona para o formulário de saída de material, onde o usuário só poderá verificar os dados.
* No GRID o usuário verá as colunas "eestoque minimo" e “estoque empresa” onde verá o estoque atual dos materiais no almoxarifado.
* No GRID o usuário verá as colunas “qtde nota entrada” e “qtde nota saída”, se clicar em cima dos números de entradas ou saídas o sistema irá redirecionar o usuário para os relatórios de entradas ou saídas de materiais. 

## Relatório material por equipe

![image](https://github.com/user-attachments/assets/517f7162-a93d-44a0-86ec-428a95af01f6)

Neste relatório é possivel ver todas as saidas de materiais por equipe e periodo.

## Relatório de materiais asbuilt

![image](https://github.com/user-attachments/assets/543f90ee-7d21-43f8-a7a1-ecee3b7ebfed)

Neste relatório é possivel visualizar todos os materiais utilizados nos projetos/ordem e compara asbuilt com requisisão de materiais finalizados.

## Transferencia de materiais

![image](https://github.com/user-attachments/assets/174a0152-1074-4bdb-a5a0-807928eef850)

É possivel transferir materiais de um centro de custo para outro nessa funcionalidade, funciona da seguinte forma:

* Código: automatico gerado pelo sistema
* Empresa saida: selecionar o centro de custo que vai sair os materiais.
* Empresa entrada: selecionar o centro de custo que vai receber os materiais.
* Data de criação: aumomatico
* Tipo movimentação: selecione um dos tipos (material eletrico, EPC, EPI, ferramentas ou  utilização empresa)
* Status: automatico
* Observação: campo facultativo caso seja necessario relatar alguma coisa.
* Novo produto: informe o código do material ou descrição (nº serie, CT, unidade e estoque atual são automaticos), informe a quantidade e clica em adicionar, repita esse processo para todos os materaias e clique em salvar.

## Consulta e status das transferencias

![image](https://github.com/user-attachments/assets/436ba29f-0ad4-4ef4-8f69-c8ee6e5b4945)

tela de consulta transferencias e status de cada etapa.

* Solicitado: usuário faz a solicitação de transferencia.
* Em aprovação: usuário que solicitou coloca neste status para submetar a aprovação do almoxarifado
* Em atendimento: almoxarifado recebe a solicitação e informa que está tratando a solicitação.
* Separado: almoxarifado verifica se possue os materiais solicitados e separa, tem a opção de não atender todo o solicitado por não possuir no estoque físico, separar somente os produtos e quantidades existentes.
* Atendido: pessoal do almoxarifado de destino pega os materiais para tranporto (em transito).
* Aguardando entrega: material está em transito e não foi recebido pelo centro de custo recebedor.
* Entregue: pessoal do centro de custo recebedor confere os materiais e recebe (caso esteja faltando algim material do que foi solicitado, ele recebe somente a quantidade conferida e recebida. o centro de custo que enviou os materiais recebe a transferencia de volta com observação das quantidades recebidas).
* Finalizado: o centro de custo de origem confere todas os itens e quantidades recebidas pelo centro de destino e finaliza, caso tenha quantidade ou material não recebido pela rigem, o mesmo abre uma auditoria para apurar o odorrido no transporte desses materiais.
* Cancelado: uma transferencia pode ser cancelada se estiver no status de solicitação.

## Almoxarifado/Inventario

![image](https://github.com/user-attachments/assets/b0807a8d-6d3c-45ce-9e59-7343a5fb176b)

![image](https://github.com/user-attachments/assets/f4b742f0-dffe-40e8-9d29-de6312428062)

Criar inventário

* Código: automático pelo sistema
* Empresa/centro de custo: seleciona um centro de custo no qual será inventariado.
* Data invetário: Informe a data do inventário.
* Status: automatico
* tipo movimentação: selecione o tipo de movimentação, pode ser (material eletrico, EPC, EPI, ferramenta/eletronico ou utilização empresa).
* Responsável: selecione o responsável pelo inventário.
* Responsável contagem: Selecione quem serão os responsáveis pela contagem dos produtos, este campo é obrigatório.
* Observação geral: este campo é facultativo, serve para colocar alguma informação sobre o inventário.
* Clicar em salvar
* Inserir matrial/produto: informe o cód. SAP ou descrição, o sistema buscará nº de seria, CT e unidade, clicar em adicionar.
Adicionar todos os produtos: no sistema existe a possibilidade de buscar todos os produtos do centro selecionado, desde que possua entradas no estoque. O sistema vai mostrar todos os produtos na grid mesmo com saldo zero.

![image](https://github.com/user-attachments/assets/716ab28a-c70a-47e1-aa88-82860988b39b)

os produtos podem ser editados ou excluidos da grid depos de inseridos, somente se o status ainda estiver como solicitação.

* Clicar no botão solicitação para em aprovação.

Tela de consulta inventários em todos os status, são eles: elaboração, aberto, justificativa, finalizado e cancelado.

* Elaboração: mostra todos os inventarios solicitados no sistema.
* Aberto: neste status o solicitante não pode mais editar o invetario para alterações, é enviado para o almoxarifado para tratamento.
* Justificativa: o almoxarifado confere a contagem e preenche a tela de qtd contado.
* Finalizado: após inserir as quantidades contadas o almoxarifado finaliza o invetário, o sistema atualiza todo o estoque do centro inventariado.
* Cancelado: caso seja necessário o almoxarifado pode cancelar um solicitação de invetário. Somente o almoxarifado pode fazer esse cancelamento
* Exportar para Excel: o almoxarifado pode exportar a solicitação com os produtos para o Excel e preencher as colunas de quantidade contada e justificativa (essa por sua vez só é obrigatório se a contagem estiver divergente da quantidade do estoque atual).

![image](https://github.com/user-attachments/assets/0f8f4e16-a5a4-4115-a8ed-c4dcea5e7b9b)

* Importar Excel: após exportar para o excel e preencher os campos solicitados, o usuário salva a planilha e faz importação para o sistema (tela acima).
* Clicar no botão aberto para finalizado, o sistema atualiza todo op estoque do centro inventariado.
* Status: os status são automaticos de acordo com cada etapa alterada.
* Anexos: os usuário podem inserir anexos relativos ao inventario realizado para o centro.

## Estoque SAP

![image](https://github.com/user-attachments/assets/dcfc9258-2dc3-4067-876e-1cd9e247aaa6)

Neste menu o usuário pode importar uma planilha em excel extraida do SAP, transação MB52 e comparar o estoque da parceira com o da concessionária em tempo real, desta forma pode fazer o inventario com mais acertividade.

![image](https://github.com/user-attachments/assets/b6dbec97-679e-477d-a039-70526afbf71f)

* Código: automático pelo sistema
* Data inclusão: automatico pelo sistema
* Cadastrado por: usuário que está fazendo a importação.
* Importar Excel: após baixar a planilha Excel da MB52 o usuário importa a planilha e clica em salvar.

![image](https://github.com/user-attachments/assets/a198ec45-6975-466d-9e6e-a89a45cf5792)

aparecerá a tela acima com o resultado da comparação da qtd concessionária versus qtd empresa, o sistema faz a diferença entre empresa e concessionaria, o resultado pode ser correto, negativo ou positivo.

* Correto: o estoque concessionaria está igual ao estoque empresa
* Negativo: quantidade concessionária está maior que a quantidade empresa
* Positivo: quantidade empresa está maior que a quantida e concessionária.
* Exportar excel: o resultado pode ser exportado para o excel para as devidas tratativas.
