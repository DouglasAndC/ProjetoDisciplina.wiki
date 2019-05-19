<h1>Feito por Douglas Andrade Cerqueira da Silva</h1>
<table>
<tr>
<th>Identificador</th>
<th>UC001</th>
</tr>
<tr>
<th>Nome</th>	
<th>Afiliação de Cliente</th>
</tr>
<tr>
<th>Atores</th>	
<th>Cliente(principal)</th>
</tr>
<tr>
<th>Complexidade</th>
<th>Alta</th>
</tr>
<tr>
<th>Regras de Negócio</th>	
<th><a href="https://github.com/DouglasAndC/ProjetoDisciplina/wiki/Regras-de-neg%C3%B3cio">RN1, RN2 e RN3</a></th>
</tr>
<tr>
<th>Pré-Condições</th>	
<th>Formulário de Afiliação do Cliente exibido</th>
</tr>
<tr>
<th>Pós-condição</th>	
<th>E-mail para validação de contato enviado, Informação</th>
</tr>
<tr>
<th>Pontos de Inclusão</th>	
<th>Não há</th>
</tr>
<tr>
<th>Ponto de Extensão</th>
<th>Não há</th>
</tr>
</table>

<table>
<tr>
<th colspan="2">Fluxo Principal</th>
</tr>
<tr>
<th>Ações do Ator</th>	
<th>Ações do Sistema</th>
</tr>
<tr>
<th>1.Cliente informa seu email, CPF (CNPJ, se for pessoa jurídica) e senha valida </th>	
<th>
2.O sistema valida se CPF (ou CNPJ) e email já existem no cadastro (RN1)

3.Sistema exibe formulário de identificação do Cliente (nome, endereço residencial e comercial)
</th>
</tr>
<tr>
<th>
4.Cliente preenche formulário de identificação e o envia.	
5.Sistema valida e armazena os dados
</th>
<th>
6.Sistema muda o acesso do Cliente para “aguardando confirmação email”

7.Sistema envia o email para validação

8.Sistema exibe mensagem solicitando validação do email informado
</th>
</tr>
<tr>
<th>9. Cliente acessa seu email e valida o email clicando no link validação enviado</th>	
<th>10. Sistema muda acesso do cliente para “padraoCliente”</th>
</tr>
</table>
<table>
<tr><th colspan="2">Fluxo Alternativo – Passo 2: email, cpf já existentes</th></tr>
<tr>
<th>Ações do Ator</th>
<th>Ações do Sistema</th>
</tr>
<tr>
<th>

</th>
<th>
2.Sistema informa que já existe Cliente na base de Clientes filiados

3.Sistema pede para o cliente entre em contato com o suporte

4.Sistema volta para página de afiliação

5.Volta para pagina inicial
</th>
</tr>
</table>
<table>
<tr><th colspan="2">Fluxo Alternativo – Passo 8: email não confirmado em 24 horas</th></tr>
<tr>
<th>Ações do Ator</th>
<th>Ações do Sistema</th>
</tr>
<tr>
<th>
</th>
<th>
9.Sistema apaga a instância do Cliente 
</th>
</tr>
</table>