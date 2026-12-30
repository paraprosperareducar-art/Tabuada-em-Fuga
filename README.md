# Missão Abissal V1
Node.js 18+; sem dependências externas. Execute `npm start` e abra http://localhost:3000.
## Railway
Extraia o ZIP e envie todos os arquivos da raiz ao GitHub, incluindo railway.json e a pasta public. No Railway, crie um projeto com Deploy from GitHub repo e selecione o repositório. O arquivo railway.json configura o início e a verificação de saúde. Em Settings > Networking > Public Networking, gere um domínio público. Compartilhe a URL com os alunos. Não defina PORT manualmente: o Railway fornece a variável. Mantenha uma única réplica, pois as salas ficam na memória e desaparecem em reinícios. Não é necessário banco de dados.
## Jogo
Moderador cria sala e escolhe 1–4 equipes. 5–40 jogadores, mínimo de três por equipe para as funções de comando; para haver soldados em todas, use quatro ou mais por equipe. Cada aluno abre a URL e entra com nome e código. O moderador inicia. Oito fases, 120 segundos de tarefas e 90 de matemática, avanço automático. Pontuação média por equipe. Revanche mantém conexões. Perguntas geradas proceduralmente. Os minigames desta versão são desafios de seleção, não simulações físicas. Não há eliminação. Use nomes fictícios ou apelidos. Não há persistência de salas.

## V2
Visual oceânico renovado. O moderador pode remover jogadores no lobby ou durante a partida. O jogador retorna à entrada com código preenchido e pode corrigir o nome; durante a partida preserva função, equipe e pontos.
