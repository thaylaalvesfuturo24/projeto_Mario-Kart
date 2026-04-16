<h1>Desafio de projeto do Felipão: Corrida Cartoon.JS</h1>

<table>
  <tr>
    <td>
      <img src= "/header.gif" alt="Corrida" width="200">
    </td>
    <td>
      <b>Objetivo:</b>
      <p>Nosso desafio será criar a lógica de um jogo de corrida com personagens de desenho, simulando disputas com base em atributos e regras definidas.</p>
    </td>
  </tr>
</table>

<h2>Players</h2>
<table style="border-collapse: collapse; width: 800px; margin: 0 auto;">
  <tr>
    <td style="border: 1px solid black; text-align: center;">
      <p>Bob Esponja</p>
    </td>
    <td style="border: 1px solid black; text-align: center;">
      <p>Velocidade: 4</p>
      <p>Manobrabilidade: 3</p>
      <p>Poder: 3</p>
    </td>

    <td style="border: 1px solid black; text-align: center;">
      <p>Patrick Estrela</p>
    </td>
    <td style="border: 1px solid black; text-align: center;">
      <p>Velocidade: 3</p>
      <p>Manobrabilidade: 4</p>
      <p>Poder: 4</p>
    </td>

    <td style="border: 1px solid black; text-align: center;">
      <p>Lula Molusco</p>
    </td>
    <td style="border: 1px solid black; text-align: center;">
      <p>Velocidade: 2</p>
      <p>Manobrabilidade: 5</p>
      <p>Poder: 2</p>
    </td>
  </tr>

  <tr>
    <td style="border: 1px solid black; text-align: center;">
      <p>Sandy Bochechas</p>
    </td>
    <td style="border: 1px solid black; text-align: center;">
      <p>Velocidade: 4</p>
      <p>Manobrabilidade: 4</p>
      <p>Poder: 5</p>
    </td>

    <td style="border: 1px solid black; text-align: center;">
      <p>Sr. Sirigueijo</p>
    </td>
    <td style="border: 1px solid black; text-align: center;">
      <p>Velocidade: 2</p>
      <p>Manobrabilidade: 2</p>
      <p>Poder: 5</p>
    </td>

    <td style="border: 1px solid black; text-align: center;">
      <p>Plankton</p>
    </td>
    <td style="border: 1px solid black; text-align: center;">
      <p>Velocidade: 3</p>
      <p>Manobrabilidade: 4</p>
      <p>Poder: 3</p>
    </td>
  </tr>

  <tr>
    <td style="border: 1px solid black; text-align: center;">
      <p>Gary</p>
    </td>
    <td style="border: 1px solid black; text-align: center;">
      <p>Velocidade: 3</p>
      <p>Manobrabilidade: 3</p>
      <p>Poder: 2</p>
    </td>

    <td style="border: 1px solid black; text-align: center;">
      <p>Larry a Lagosta</p>
    </td>
    <td style="border: 1px solid black; text-align: center;">
      <p>Velocidade: 5</p>
      <p>Manobrabilidade: 3</p>
      <p>Poder: 4</p>
    </td>
  </tr>
</table>

<p></p>

<h3>🕹️ Regras & mecânicas:</h3>

<b>Jogadores:</b>

<input type="checkbox" />
<label>O computador deve receber dois personagens para disputar a corrida em um objeto cada</label>

<b>Pistas:</b>

<ul>
  <li>
    <input type="checkbox" />
    <label>Os personagens irão correr em uma pista aleatória de 5 rodadas</label>
  </li>

  <li>
    <input type="checkbox" />
    <label>A cada rodada, será sorteado um bloco da pista: reta, curva ou confronto</label>

    <ul>
      <li>
        <input type="checkbox" />
        <label>RETA: rola dado + VELOCIDADE → vencedor ganha 1 ponto</label>
      </li>

      <li>
        <input type="checkbox" />
        <label>CURVA: rola dado + MANOBRABILIDADE → vencedor ganha 1 ponto</label>
      </li>

      <li>
        <input type="checkbox" />
        <label>CONFRONTO: rola dado + PODER → perdedor perde 1 ponto</label>
      </li>

      <li>
        <input type="checkbox" />
        <label>Nenhum jogador pode ter pontuação negativa</label>
      </li>
    </ul>
  </li>
</ul>

<b>Condição de vitória:</b>

<input type="checkbox" />
<label>Ao final, vence quem acumulou mais pontos</label>