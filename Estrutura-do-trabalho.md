# Tabela da estrutura do trabalho
<table>
  <tr>
    <td><strong>Fase</strong></td>
    <td><strong>Flag</strong></td>
    <td><strong>Tarefa</strong></td>
    <td><strong>Erros a serem identificados</strong></td>
    <td><strong>Solução proposta para a implementação</strong></td>
  </tr>
  <tr>
    <td rowspan="4">Pré processamento</td>
    <td rowspan="3">-p</td>
    <td>Desconsiderar tabulações, quebra de linhas e espaços desnecessários</td>
    <td rowspan="4">-</td>
    <td rowspan="4">A decidir</td>
  </tr>
  <tr>
    <td>Retirar Comentários</td>
  </tr>
  <tr>
    <td>Resolver "ECHO IF"</td>
  </tr>
  <tr>
    <td>-m</td>
    <td>Expandir macros</td>
  </tr>
  <tr>
    <td rowspan="15">Passagem única</td>
    <td rowspan="15">-o</td>
    <td rowspan="2">Scanner</td>
    <td>Tokens inválidos</td>
    <td rowspan="2">A decidir</td>
  </tr>
  <tr>
    <td>Dois rótulos na mesma linha</td>
  </tr>
  <tr>
    <td rowspan="5">Parser</td>
    <td>Diretivas inválidas</td>
    <td rowspan="5">A decidir</td>
  </tr>
  <tr>
    <td>Seção inválida</td>
  </tr>
  <tr>
    <td>Instruções inválidas</td>
  </tr>
  <tr>
    <td>Instruções com a quantidade de operando inválida</td>
  </tr>
  <tr>
    <td>Tipo de argumento inválido</td>
  </tr>
  <tr>
    <td rowspan="8">Análise semântica</td>
    <td>Declarações e rótulos ausentes</td>
    <td rowspan="8">A decidir</td>
  </tr>
  <tr>
    <td>Seção TEXT faltante</td>
  </tr>
  <tr>
    <td>Declarações e rótulos repetidos</td>
  </tr>
  <tr>
    <td>Pulo para rótulos inválidos</td>
  </tr>
  <tr>
    <td>Pulo para seção errada</td>
  </tr>
  <tr>
    <td>Diretivas ou instruções na seção errada</td>
  </tr>
  <tr>
    <td>Divisão por zero (para constante)</td>
  </tr>
  <tr>
    <td>Modificação de um valor constante</td>
  </tr>
</table>