
<table width="500">
<tr width="500">
<th>Identificador</th>	
<th>UC003</th>
</tr width="500">
<tr>
<th>Nome</th>	        
<th>Elaboração de orçamento</th>
</tr>
<tr>
<th>Atores</th>	        
<th>Prestador(principal) e Cliente</th>
</tr>
<tr>
<th>Complexidade</th>     	
<th>Alta</th>
</tr>
<tr>
<th>Regras de Negócio</th>
<th>RN4 e RN5</th>
</tr>
<tr>
<th>Pré-Condições</th>	
<th>O cliente deve solicitar um serviço</th>
</tr>
<tr>
<th>Pós-condição</th>	
<th>O cliente deve aprovar o orçamento</th>
</tr>
<tr>
<th>Ponto de Inclusão</th>	
<th>Não há</th>
</tr>
<tr>
<th>Ponto de Exclusão</th>	
<th>Não há</th>
</table>

<table widht ="200">	 
<tr>
<th colspan="2">Fluxo Principal</th>
</tr>
<tr>
<th>Ações do Ator</th>	
<th>Ações do Sistema</th>
</tr>
<th>1. O cliente solicita o orçamento do serviço.</th>
<th>
2. Sistema verifica a disponibilidade do Prestador de serviço

3. Sistema envia a solicitação do orçamento para o prestador de serviço.
</th>
</tr>
<tr>
<th>
4.Prestador elabora orçamento do serviço.

5.Prestador de serviço envia o orçamento para o Sistema
</th>	
<th>6.O sistema envia o orçamento para o cliente.</th>
</tr>
<tr>
<th>
7.O cliente consulta o orçamento.

8.O cliente aprova o orçamento.</th>
<th>9.O sistema informa para o prestador a confirmação do cliente.</th>
</tr>
</table>
<table widht ="200">
<tr>
<th colspan = "2">Fluxo alternativo- Passo 6 - Rejeição do orçamento</th>
</tr>
<tr>
<th>Ações do Ator</th>	
<th>Ações do Sistema</th>
</tr>
<tr>
<th>
6.1 O cliente rejeita o orçamento.

6.2  O Sistema informa o Prestador de serviço.
</th>
<th>6.3  O Prestador elabora outro orçamento.</th>
</tr>
</table>	