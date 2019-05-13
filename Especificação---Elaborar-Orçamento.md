
***
<h1>Feito por Mateus Mosquera Vaz Pinto</h1>
<table>
<tr>
<th>Identificador</th>	
<th>UC003</th>
</tr>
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
<th>RN6,RN7 e RN8</th>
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

<table>	 
<tr>
<th colspan="2">Fluxo Principal</th>
</tr>
<tr>
<th>Ações do Ator</th>	
<th>Ações do Sistema</th>
</tr>
<th>1. Cliente procura qual serviço ele quer solicitar.</th>
<th>
2. Sistema envia os prestadores disponíveis para realizar o serviço.
</th>
</tr>
<tr>
<th>
3. Cliente seleciona um prestador de serviço.
</th>	
<th>4. Sistema exibi os dados do prestador.</th>
</tr>
<tr>
<th>
5. Cliente solicita o serviço do prestador selecionado.
</th>
<th>6. Sistema envia a solicitação para o prestador.</th>
</tr>
<tr>
<th>7. Prestador verifica disponibilidade.</th>
<th>8. Sistema valida o contrato.</th>
</tr>
<tr>
<th>9. Cliente escolhe o(s) horário(s).</th>
<th>
10. Sistema valida o(s) horário(s).

11.Sistema envia o(s) horário(s) para o prestador.
</th>
</tr>
<tr>
<th>
12. Prestador elabora o orçamento.

13. Prestador envia o orçamento para o Sistema.
</th>
<th>14. Sistema envia o orçamento para o cliente.</th>
</tr>
<tr>
<th>
15. Cliente aprova o orçamento

16. Cliente envia a aprovação para o Sistema.
</th>
<th>17. O Sitema envia a aprovação para o Prestador.</th>
</tr>
</table>
<table>
<tr>
<th colspan = "2">Fluxo alternativo- Passo 7 - Prestador Indisponível</th>
</tr>
<tr>
<th>Ações do Ator</th>	
<th>Ações do Sistema</th>
</tr>
<tr>
<th>
7.1 Prestador recusa a solicitação do serviço.
</th>
<th>7.2 Sistema mostra outros Prestadores para o cliente.</th>
</tr>
</table>
<table>
<tr>
<th colspan = "2">Fluxo alternativo- Passo 15 - Rejeição do orçamento</th>
</tr>
<tr>
<th>Ações do Ator</th>	
<th>Ações do Sistema</th>
</tr>
<tr>
<th>
15.1 O cliente rejeita o orçamento.
</th>
<th>15.2  O Sistema informa o Prestador de serviço.</th>
</tr>
<tr>
<th>15.3 Prestador elabora outro orçamento.</th>
<th></th>
</tr>
</table>	
