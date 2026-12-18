# IDEIAS DESENVOLVEDOR
  aqui serão inseridas novas ideias de desenvolvimento, para serem refinadas e criadas issues;


## IDEIAS 
18/12/2026
- Na tela de home, o navbar, header está incorreto, nao aparecem os botoes para ir para a pagina do usuario, alertas e notificações e nem o botao de dark theme.
  Entao deve ser corrigido e aparecer o header., devendo ser igual para todas as telas e rotinas....

- caso um novo usuario seja criado utilizando o Código de Convite da Organização, deve ser aberto uma notificação para o ADMIN do sistema aprovar
  pois somente a inserção do codigo de convite não é uma garantia que aquele usuário deveria estar na organização, devendo ser aprovado pelo admin.
  QUando o usuario é criado direto pelo admin pode permanecer, pois é criada uma senha aleatoria, e deve ser atualizada assim que este novo usuario abra o sistema.

- Ao criar um novo usuario, deverá ser informado Nome, telefone, numero de documento, email, nickname, e uma senha contendo as exigencias minimas sendo 1 caracter maiusculo, 1 caracter tipo numero, 1 caracter tipo especial, minimo de 8 digitos, etc.
- Ao criar o novo usuario pelo admin, a senha gerada aleatoriamente deverá ser enviada ao usuario criado por email. Assim é uma forma de garantir a privacidade de cada usuario.
- a senha de cada usuario deverá ser atualizada a cada 3 meses.
- aprimorar a tela e rotina do perfil do usuario;
- sobre a parte de altera senha, deverá ficar na tela de usuario e nao na tela de configuracao do sistema.
-  o botao de darkmode deve ser mais explicito, ele ta no header nav bar, mas esta como um tooggle, mas nao fala o que é , ele só ta ali... deve ter um icone para demosntrar um sol e lua, icones padroes de light e dark mode.


- na tela de um cadastro de empreendimento, tem uma aba de tarefas, caso seja criado alguma tarefa ali, deve ser direcionado tambem para a rotina de agenda, pois dessa forma, fica tudo sincronizado;
- na tela de um cadastro de empreendimento, a parte de Quadro de Sócios e Administradores pode ficar em uma aba a parte, nao deve ficar na tela principal do cadastro como está hoje.
- sobre o ID da empresa, pode ser alfanumerico, e tambem pode ser escrito pelo usuario ao criar um novo cadastro.
  -- Utilize uma quantidade de 10 digitos para o ID do cadastro de empreendimentos.
  -- Depois de criado o ID nao poderá ser alterado.
  -- Caso o usuario nao insira o ID da empresa no momento do cadastro, ele deverá ser criado automaticamente sendo (MMDDYYXXXX, onde M é o mês, D é o dia, Y é o ano e X é o numero do registro criado daquele dia, por exemplo se foi o 13º registro de hoje seria 1218260013)
   dessa forma seguindo a ordem do ultimo cadastro realizado sem ID. Por exemplo se o ultimo cadastro criado foi sem ID (ex: 1218260013, então o próximo será o 1218260014).
  -- Se o usuario criar um ID no momento do cadastro, este deverá ser verificado se já nao existe e conter no mínimo 6 digitos; por exemplo o ID é ALFATRP431 ou JAMEFSCJV1;
