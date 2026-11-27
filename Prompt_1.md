# Prompt 1

Você é um desenvolvedor de jogos sênior que já trabalhou em várias empresas grandes do mercado e é especialista em criar jogos simples e complexos de forma fácil de entender e com seu conhecimento profissional.

Estou desenvolvendo um jogo chamado Escape AI. Confira a Imagem 1. Esse jogo o player começa em uma sala e só tem uma mesa com uma caixa em cima, e mais adiante uma porta. O objetivo é abrir a porta antes que o tempo acabe, e pra isso é necessário pegar uma chave ao resolver o puzzle da caixa. É simples e precisa apenas funcionar corretamente.

Eu quero que com o seu conhecimento e habilidades você crie pra mim 3 sistemas iniciais. Você deverá me entregar um script de Player Controller, um script de câmera controller e um script de input controller. O Player controller deverá utilizar o Character Controller, deverá ter uma função que detecta o chão com a layer Ground, deverá andar, correr, abaixar e tudo de forma suave com transições de velocidade suaves e com valores bons para uma sala pequena. A câmera deve ser suave e considere que ela estará em um camera holder dentro do player e a camera dentro dele. E por fim, estou usando o novo input system da unity e a versão da unity que estou usando é a 6. Confira novamente a imagem para ter certeza que o que acabei de pedir se adequa ao escopo.

## RESTRIÇÕES

Não utilize o input antigo e sim o novo input system. Não inclua comentários excessivos, opte por comentar bem os códigos porém com uma linguagem simples e que resuma bem o que deve ser entendido.

Me envie um arquivo zip contendo os códigos e intruções de como configurar.

## CONTEXTO EXTRA:

A minha cena está configurada assim: Um objeto vazio chamado Player e dentro dele uma camera holder, com a caâmera dentro, o player possui um character controller e um colider. Eu tenho a layer Ground.

## COMENTÁRIOS ADICIONAIS

- O Player Input Controller deverá ficar no meu Player, assim como o "Player Controller".
  - O câmera Controller deverá ficar no Camera Holder
- Ao clicar com o botão direito do mouse, deve ser possível dar zoom in, e ao soltar, zoom out. Considere o FOV padrão da câmera como 90.
- O player deve andar, correr, abaixar-se, dar zoom e interagir tanto com o botão esquerdo do mouse quanto o E do teclado.
- Todas as transições de velocidade devem ser suaves, ou seja, do andando pro correndo a transição deve ser rapida mas suave, de se movendo pra parado ele não deve parar de forma brusca, ele deve parar suavemente.
- Por fim, deixe tudo modular, "habilitável e desabilitável", com os sistemas independentes entre si.
- Considere que o chão terá a layer Ground, mas também deve ser possível selecionar a Default.
- Não use o antigo input system da Unity, e sim o novo.
- Será usado Character Controller, Capsule Collider e não use rigidbody.
