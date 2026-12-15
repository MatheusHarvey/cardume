# Cardume 🐟

Um jogo de festa sobre ficar com a maioria. A TV mostra uma situação ou uma coisa, e cada um vota **Cringe** ou **Based** no celular. Quem fica no lado menor leva a mordida do tubarão.

**Jogar:** abra o link do GitHub Pages deste repositório na TV ou no notebook. Os jogadores entram pelo QR Code que aparece na tela.

> ⚠️ **Conteúdo adulto.** Os níveis finais têm humor ácido e humor negro.

## Como funciona

1. **A TV mostra um item.** Ele pode ser uma situação ("Chover num enterro") ou um gosto, como um objeto ou algo da cultura pop ("Um DVD do Michael Jackson").
2. **Cada um vota Cringe ou Based** no celular, em poucos segundos.
3. **Os peixes nadam para o lado que escolheram.** Quem ficou no lado menor perde uma vida. Empate não morde ninguém. Quem não votou a tempo fica boiando e também perde uma vida.
4. **A turma decide quando seguir:** o resultado e a pesquisa do INPEC ficam na tela. A rodada avança quando 2/3 dos jogadores tocam em "Pronto" no celular, tubarões incluídos, ou quando alguém toca em Próxima na TV.
5. **Sem vidas, você vira tubarão:** continua jogando e aposta em quem vai levar a próxima mordida.
6. **Quando sobram 2 peixes, eles vencem juntos.**

## A escalada

O nível acompanha as vidas perdidas pela turma: quanto mais mordidas, mais pesado. Assim o humor negro sempre cai na reta final, com 3, 5 ou 7 vidas. Quando sobram 3 peixes, o jogo vai no mínimo para o nível 4.

1. Dia a dia
2. Constrangimento
3. Ácido
4. South Park
5. Humor negro: morte, traição, segredos de família, dinheiro, corpo, fé e pequenos crimes. O jogo sorteia primeiro o tema e não repete os dois últimos, para nenhum dominar a reta final.

Todos os níveis misturam situações com itens de **gosto**, como objetos, comidas e cultura pop. São eles que dividem a turma e quebram a lógica de que "quanto mais pesado, mais cringe".

## A pesquisa do INPEC

Depois de cada votação, entra a pesquisa do **INPEC**, o Instituto Nacional de Pesquisa e Estatística Comportamental. É um instituto inventado, mas os números seguem uma lógica:

- Cada item tem um resultado de base fixo, pensado para ser plausível. "Chorar no Uber", por exemplo, começa com 72% de cringe.
- Cada item também tem um número fixo de entrevistados, entre 800 e 2.600, e uma **metodologia** fictícia, mas crível, sempre a mesma para aquele item: entrevistas presenciais, pesquisa telefônica, painel online ponderado ou monitoramento de tweets, publicações e comentários em redes sociais. A metodologia mexe na margem de erro, e as análises de redes sociais têm margem maior.
- A manchete muda de jeito a cada rodada ("Para 72% dos brasileiros...", "Apenas 28% dos tweets analisados veem isso como based", "País dividido...").
- **Comunicados oficiais:** quando a turma vota muito longe do Brasil, o INPEC solta uma nota, como "o resultado desta sala foi enviado para auditoria". Quando a turma acerta em cheio, o instituto dá os parabéns.
- **Os votos de vocês entram na amostra.** A cada partida, a pesquisa se mexe um pouquinho na direção da turma.

A TV compara o Brasil com o cardume numa barra e diz quantos pontos a turma está mais based ou mais cringe que o país.

## O fim do jogo

O fim tem três telas:

1. **Vencedores:** os peixes que sobraram, com coroa, e um resumo da partida.
2. **Fichas dos peixes:** cada jogador tem uma ficha, com o peixe do jeito que terminou e um **radar de 5 pontas**, uma por nível. Cada ponta vai de 0 a 7 e conta as rodadas daquele nível em que o peixe votou com a maioria. Quem morreu cedo fica com as pontas dos níveis finais vazias. Uma linha tracejada mostra a média do cardume. A ficha também traz o % de votos com o cardume, o % de votos iguais à maioria do Brasil na pesquisa do INPEC, os votos dados e as apostas certeiras como tubarão. Cada celular mostra a ficha do próprio jogador.
3. **Estatísticas da noite:** as conquistas ilustradas e o gráfico **Escala Cringe-Based da noite**, que coloca todos os itens da partida contra a linha do Brasil.

**Conquistas que sempre podem aparecer:** Tubarão mais faminto, Peixe mais solitário, Cidadão médio, Fora da curva, Item mais polêmico e Consenso da noite.

**Conquistas sorteadas (4 de 8 a cada partida):** NPC da Noite, Alienígena Social, Profeta do Caos, Maria Vai com as Outras, Opinião Impopular, Sobrevivente Nato, Fiscal do Cringe e Estatisticamente Impossível. As três primeiras medem o mesmo que uma conquista fixa (Cidadão médio, Fora da curva e Tubarão mais faminto) e entram no lugar dela, com outro título.

## Os peixes

Cada jogador monta o próprio peixe no celular enquanto espera a partida começar:

- **Espécie:** lambari, piranha, xaréu, pirarucu ou baiacu.
- **Cores:** cor A para o corpo e cor B para as barbatanas e os detalhes, numa paleta fixa de 15 cores.
- **Na cabeça:** boné, cartola, chapéu de palha ou laço.
- **No rosto:** óculos escuros, óculos de grau, monóculo ou bigode.

Também dá para sortear um visual. Sem escolher, a cor A vem da ordem de entrada e a cor B acompanha a espécie.

A cara do peixe muda conforme as vidas acabam: ele começa feliz, fica preocupado e entra em pânico na última vida. As mordidas também ficam marcadas no corpo, para dar para ver mesmo de óculos: a primeira arranca um pedaço da cauda, a segunda um pedaço das costas e a terceira, no modo de 5 vidas, um pedaço da barriga. Quando morre, fica com olhos de X, um tom esverdeado de podre, manchas e linhas de fedor. Os vencedores ganham coroa.

## Destaques

- **331 itens** nos 5 níveis (71 no nível 4 e 118 no nível 5), com cerca de 40% de gosto.
- **3, 5 ou 7 vidas** (padrão 5) e **8, 12 ou 15 segundos** para votar (padrão 12). Com 5 vidas, uma partida tem perto de 25 rodadas, uns 15 a 20 minutos.

## Requisitos

- **Um aparelho para a mesa:** TV, notebook ou tablet. Ele controla a partida e precisa ficar com a página aberta.
- **Um celular por jogador**, com internet. São precisos pelo menos 3 jogadores.
- **Comunicação em tempo real:** usa o mesmo Firebase dos outros jogos, no caminho `salas`.

## Créditos

Ideia de Matheus "Harvey" Jeronimo. Feito com ajuda do Claude, para as noites com os amigos.
