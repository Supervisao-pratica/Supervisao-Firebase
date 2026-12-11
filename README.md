# Supervisao-Firebase

## Acesso do visitante (V95)

O perfil visitante consulta somente `banco_senac/consulta_visitante`, com totais agregados por modalidade, UF, região e cidade. Não recebe cadastros individuais, nomes, contatos, observações, históricos ou planejamentos. As regras negam qualquer gravação pelo visitante e bloqueiam a leitura da base principal e de suas partes.

O administrador mantém o acesso integral. As permissões dos usuários de planejamento permanecem inalteradas. A consulta agregada é atualizada pelo aplicativo administrativo a partir da base já confirmada na nuvem, sem bloquear o salvamento. Gerações repetidas são ignoradas; erros nesta consulta não interrompem o fluxo principal. A tela do visitante informa a data de publicação dos indicadores.

`firestore.rules` e `firebase.json` versionam a configuração de acesso. Não publicar backups ou bases reais neste repositório.
