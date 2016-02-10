Instruções para a configuração de autenticação no banco de dados mongodb.

Para criar usuários na primeira vez deve-se subir o serviço do mongo sem autenticação, ou seja realizando o comando:

mongod

Entrar no banco admin a partir do comando:

use admin 

E nesse momento criar o novo usuário seguindo os seguintes critérios:

db.createUser({user:"login do usuário", pwd:"senha", roles:[ "autorização" ] } )