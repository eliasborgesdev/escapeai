# Prompt 2

Perfeito, agora vamos fazer o sistema de interação. Ele deverá funcionar da seguinte forma:

- O player olha na direção de algo, e terá um Raycast. Se esse algo tiver a layer Interactable, ele irá detectar.
- O Crosshair (tenho 2 crosshairs na cena, um que é a bolinha e outro o de interação) deverá trocar da bolinha para o de interação, e o de interação deve crescer suavemente um pouco. Ao trocar de volta para a bolinha, o de interação diminui de tamanho até ficar igual o da bolinha suavemente e aí sim troca pra bolinha.
- Deverá aparecer um texto (que já tem no canvas) abaixo do crosshair que diz algo que eu quiser escrever.
- O sistema deve ser também modular.
- O sistema de abrir a porta (após a conclusão do puzzle onde pegamos a chave e aí sim com essa chave podemos abrir a porta) e o sistema do puzzle (clicamos pra interagir com o objeto que terá o script do puzzle e aí abre uma imagem com 3 botões com números e que devemos clicar na ordem correta para concluir, e um botão de fechar a imagem) deverão funcionar com esse sistema de interação. Após concluir o puzzle, ele fecha, e não deve ser possível concluir de novo. Sendo então o player obrigado a ir abrir a porta.
- Ao abrir a porta, não devemos conseguir fechá-la. A porta que tenho é um pivot no canto esquerdo da porta, e a porta está dentro do pivot, dessa forma facilitando na hora de abrir.

Você deverá criar o sistema de interação + puzzle box + abrir porta.

Siga o mesmo estilo dos códigos anteriores e a forma de entrega.
