# PREDICT — Luta Estratégica (protótipo online)

Jogo de luta 2D original para dois jogadores, com salas por código e escolhas secretas.

## Requisitos
- Node.js 18 ou superior
- npm

## Rodar no computador
1. Extraia o ZIP.
2. Abra um terminal dentro da pasta `duelo_online`.
3. Execute:
   ```bash
   npm install
   npm start
   ```
4. Abra `http://localhost:3000`.

Para testar dois jogadores no mesmo computador, abra a página em duas janelas ou navegadores.

## Colocar online para jogar à distância
Este projeto precisa ser publicado em um serviço que rode Node.js e mantenha conexões WebSocket, como Render ou Railway.

Configuração típica:
- Build command: `npm install`
- Start command: `npm start`
- Runtime: Node.js
- O serviço deve permitir WebSockets.
- Não é necessário configurar banco de dados para este protótipo.

Depois da publicação, compartilhe o endereço público do jogo. Um jogador cria a sala e envia o código de seis caracteres ao amigo.

## Regras implementadas
- 2 jogadores por sala.
- Host cria a sala e o convidado entra com o código.
- Cada jogador escolhe um personagem original.
- Cara ou coroa define o primeiro atacante.
- 10 pontos de vida por jogador.
- 10 turnos no máximo.
- Atacante e defensor escolhem entre cima, baixo e frente.
- A escolha não é transmitida aos outros jogadores.
- Quando ambos confirmam, o servidor revela e calcula o resultado.
- Movimento igual bloqueia; movimento diferente causa 1 de dano.

## Limitações desta primeira versão
- As animações são protótipos geométricos originais, ainda não são sprites finais quadro a quadro.
- Se um jogador fechar a página durante a partida, a sala mostra a desconexão; reconexão automática ainda não está implementada.
- Salas são mantidas em memória. Reiniciar o servidor encerra as salas.
- O código precisa ser hospedado em um servidor Node.js para funcionar entre cidades. Abrir o HTML localmente não cria multiplayer pela internet.

## Próximas melhorias recomendadas
- Sprites originais com animações idle, ataque alto/baixo/frente, bloqueios, dano, vitória e derrota.
- Reconexão por código e retomada de partida.
- Temporizador de escolha e desistência.
- Tela de resultados e revanche.
- Melhorias de acessibilidade e controles mobile.
