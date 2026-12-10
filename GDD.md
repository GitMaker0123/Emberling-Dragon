# Emberling Dragon — GDD consolidado (pré-produção)

## História e mundo
Aethelgard, extremo norte do continente. Um dragão pacífico e medroso é confundido com uma ameaça: gagueja de medo, parecendo rugir, e tropeça com a boca aberta, parecendo atacar. Soldados enviados para expulsá-lo recuam e o rei declara guerra. O Arquimago Pendragon captura e miniaturiza o dragão, levando-o em um pote à Grande Torre Cardeal. O pote é deixado aberto e o dragão foge, procurando a cura e uma saída. Toda a campanha ocorre dentro da torre, sem capítulos ou atos. Dragões anteriores foram estudados e tiveram um fim hediondo; suas escamas abandonadas foram apropriadas por outros seres.

## Áreas (ordem estrutural, sem atos)
1. Laboratório de Pendragon — início e janela aberta à esquerda.
2. Aquário Esvaziado — poças e criaturas aquáticas; nado e escalada.
3. Grande Biblioteca — escalada e planar.
4. Quedas Flutuantes — pulo duplo; descoberta do pogo no Cristal de Dragão e skips.
5. Grandes Ilhas Voadoras — sistemas esquecidos do Arquimago.
6. Ala de Testes.
7. Ala de Cirurgia — horrores dos dragões miniaturizados.
8. Câmara Destruída.
9. Centro das Aberrações — área secreta, maior concentração de elites.
10. Sala de Jantar.
11. Cozinha.
12. Câmara do Arquimago — área final.
Habilidades essenciais adquiridas ao longo da exploração; todos os dragões podem concluir a campanha. A localização precisa dos atalhos ainda será definida.

## Linhagens permanentes
Escolher uma no começo e permanecer com ela. Fire: queimadura, parry com faíscas. Ice: lentidão, pulso frio. Lightning: descarga veloz, recuperação pós-parry. Light: feixe preciso, recuperação de estamina por parry. Shadow: perfuração, punição crítica. Mesma estrutura de sprites, diferenças elementais, passivas e interações. Não há transformação durante a campanha.

## Animações
0 IDLE, 1 REST, 2 WALK, 3 RUN, 4 JUMP, 5 FLIGHT, 6 DASH, 7 SKID, 8 SKID→DASH, 9 SKID→RUN, 10 SKID→JUMP, 11 CLAW, 12 BITE, 13 BREATH, 14 BACKDASH, 15 DEFEND/PARRY, 16 TURN, 17 SWIM, 18 CLIMB. SWIM (17) e CLIMB (18) terão 8 a 10 quadros cada, por linhagem. As duas linhas ainda faltam nos assets recebidos. Salto duplo, pogo e demais técnicas poderão reutilizar ou receber quadros próprios.

## Progressão
12 chefes (10 comuns, 2 secretos), 24 elites. Escamas: 3 por chefe comum, 5 por secreto, 1 por elite: 64 por campanha. Quatro Maestrias (Física, Vital, Elemental, Defesa). Investimento livre; 16 em cada para equilíbrio ou até 64 em uma. Skill Tree independente: Movimentação, Ataque, Defesa, Vida e Magia; cada habilidade tem nível 0 bloqueado, 1 Novato Absoluto, 2 Básico, 3 Intermediário, 4 Mestre. Fonte de pontos e números de balanceamento pendentes. Cristal de Dragão guarda o dinheiro perdido na morte; ataque/pogo o quebra e devolve o dinheiro, pogo concede impulso. Regra para morte antes da recuperação ainda não definida.

## Conquistas
52 previstas: 12 chefes, 12 áreas, 5 maestrias (64 em cada isoladamente e 16/16/16/16), 7 conclusão (geral, cada raça, todas as cinco), 5 ramos Skill Tree, 2 economia (1 milhão acumulado, 100 mil simultâneos), 6 secretas sugeridas (pogo no cristal, skip, sem elites, chefe sem dano, 64 escamas, registros), Platina I (#50), Platina II (#51) Aquele que é o Mais Forte (todos os segredos do Laboratório, todos os pergaminhos informativos, derrotar Pendragon sem dano), #52 A Fuga Mais Medrosa (sair pela janela aberta à esquerda do início). Requisitos complementares e dependências da platina ainda a confirmar. Contabilização global persistente. A fuga não é conclusão principal na proposta.

## Controles
Suporte obrigatório a gamepad físico, teclado e touchscreen. Gamepad padrão via Gamepad API; analógico esquerdo e D-pad, ações completas, Start/Options no início/final secreto. Remapeamento e suporte a controles não padronizados são objetivos posteriores.

## Tecnologia e estado
HTML5 Canvas, JS sem dependências, resolução 480×270, passo fixo 30 Hz, render via RAF. GitHub Pages primeiro; Windows/Tauri e Android/Capacitor posteriormente. O protótipo v0.1.1 é um laboratório, não a campanha: DragonFire, plataformas, inimigos provisórios, movimentação e combate, piscina e escalada de teste. Outras linhagens, mapas finais, chefes, economia completa, maestrias, skill tree, sistema completo de conquistas, saves de campanha, áudio, builds nativas e validação real no hardware continuam pendentes.
