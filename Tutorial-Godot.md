# TuTorial Godot - Jogo de Plataforma 2D
## 1. [Apresentação](https://www.youtube.com/watch?v=96qGMPIrW0I&list=PL-oJEh-N3A3Qis2H0Mi-_jaq1c5oFd2Ty&index=1)
## 2. [Setup e Criação do Player](https://www.youtube.com/watch?v=jbnMLBDK-08&list=PL-oJEh-N3A3Qis2H0Mi-_jaq1c5oFd2Ty&index=2)
      `// ANDAR, PULAR E GRAVIDADE:
       extends KinematicBody2D

       var velocity = Vector2.ZERO #eixo x e y;
       var move_speed = 480 #velocidade;
       var gravity = 1200 #peso;
       var jump_force = -360 #pulo;

        func _physics_process(delta: float) -> void: #função nativa
	     velocity.y += gravity * delta #controla a gravidade

	     var move_direction = int(Input.is_action_pressed("move_right")) - int(Input.is_action_pressed("move_left")) #capitura os movimentos do jogador
	
	     if Input.is_action_pressed("jump"):
		  velocity.y = jump_force #ação de pular

	     velocity.x = move_speed * move_direction #ação de andar
	
	    move_and_slide(velocity)`


## 3. [Tilemap e Colisões](https://www.youtube.com/watch?v=VlCXOMzicSg&list=PL-oJEh-N3A3Qis2H0Mi-_jaq1c5oFd2Ty&index=3)
## 4. [Script e Animações do Player](https://www.youtube.com/watch?v=svUp2KmekTw&list=PL-oJEh-N3A3Qis2H0Mi-_jaq1c5oFd2Ty&index=4)
## 5. [Camera 2D e Limites](https://www.youtube.com/watch?v=bMIC7uQEjgI&list=PL-oJEh-N3A3Qis2H0Mi-_jaq1c5oFd2Ty&index=5)
## 6. [Parallax Background (+Shader)](https://www.youtube.com/watch?v=1zUD1p8KVrQ&list=PL-oJEh-N3A3Qis2H0Mi-_jaq1c5oFd2Ty&index=6)
## 7. [Fall Zone / Area 2D e Sinais](https://www.youtube.com/watch?v=GYOiIIX0s7Q&list=PL-oJEh-N3A3Qis2H0Mi-_jaq1c5oFd2Ty&index=7)
## 8. [Itens Coletáveis](https://www.youtube.com/watch?v=r28Ovl8qPlA&list=PL-oJEh-N3A3Qis2H0Mi-_jaq1c5oFd2Ty&index=8)
## 9. [Criando o Inimigo](https://www.youtube.com/watch?v=mzcVcDvGzfU&list=PL-oJEh-N3A3Qis2H0Mi-_jaq1c5oFd2Ty&index=9)
## 10. [Adicionando Dano ao Player e ao Inimigo](https://www.youtube.com/watch?v=UkwdipBVLJ8&list=PL-oJEh-N3A3Qis2H0Mi-_jaq1c5oFd2Ty&index=10)
## 11. [Criando uma Plataforma que cai](https://www.youtube.com/watch?v=04hgQcSo3vw&list=PL-oJEh-N3A3Qis2H0Mi-_jaq1c5oFd2Ty&index=11)
## 12. [Criando Plataformas Móveis](https://www.youtube.com/watch?v=Dv1mDmjudUc&list=PL-oJEh-N3A3Qis2H0Mi-_jaq1c5oFd2Ty&index=12)
## 13A. [HUD do jogo Parte 1/2](https://www.youtube.com/watch?v=Zq2ZN9cz-GY&list=PL-oJEh-N3A3Qis2H0Mi-_jaq1c5oFd2Ty&index=13)
## 13B. [HUD do jogo Parte 2/2](https://www.youtube.com/watch?v=JJ6coCW55a8&list=PL-oJEh-N3A3Qis2H0Mi-_jaq1c5oFd2Ty&index=14)
## 14. [Criando Checkpoint](https://www.youtube.com/watch?v=ktDBTfD5Y6U&list=PL-oJEh-N3A3Qis2H0Mi-_jaq1c5oFd2Ty&index=15)
## 15. [Ajustes e Efeitos com Partículas](https://www.youtube.com/watch?v=ifc4kaf6_88&list=PL-oJEh-N3A3Qis2H0Mi-_jaq1c5oFd2Ty&index=16)
## 16. [Passando de Fase (Transição com Shader)](https://www.youtube.com/watch?v=JHjCABYbZXM&list=PL-oJEh-N3A3Qis2H0Mi-_jaq1c5oFd2Ty&index=17)
## 17. [Blocos Quebráveis que Spawnam Itens](https://www.youtube.com/watch?v=mHLid_XZa3A&list=PL-oJEh-N3A3Qis2H0Mi-_jaq1c5oFd2Ty&index=18)
## 18. [Novos Inimigos (Usando Classes)](https://www.youtube.com/watch?v=N2Zrm2dbhhQ&list=PL-oJEh-N3A3Qis2H0Mi-_jaq1c5oFd2Ty&index=19)
## 19. [Inimigo que Detecta o Jogador](https://www.youtube.com/watch?v=ZvDV9_wlSE0&list=PL-oJEh-N3A3Qis2H0Mi-_jaq1c5oFd2Ty&index=20)
## 20. [Adicionando Efeitos Sonoros](https://www.youtube.com/watch?v=6beMCpTgEwM&list=PL-oJEh-N3A3Qis2H0Mi-_jaq1c5oFd2Ty&index=22)
## 21. [Blocos Empurráveis e Trampolim](https://www.youtube.com/watch?v=ZDot9za7Jr0&list=PL-oJEh-N3A3Qis2H0Mi-_jaq1c5oFd2Ty&index=23)
## 22. [Criando a Tela de GameOver](https://www.youtube.com/watch?v=QlR6fKUUS9I&list=PL-oJEh-N3A3Qis2H0Mi-_jaq1c5oFd2Ty&index=24)
## 23. [Armadilha de Serra + Pequenos Ajustes](https://www.youtube.com/watch?v=NFB8PTFl_pY&list=PL-oJEh-N3A3Qis2H0Mi-_jaq1c5oFd2Ty&index=25)
## 24. [Armadilha de Fogo + Ajuste de Vidas](https://www.youtube.com/watch?v=WYeBgwSJ3Jw&list=PL-oJEh-N3A3Qis2H0Mi-_jaq1c5oFd2Ty&index=26)
## 25. [Criação Do Boss - Parte 1 | Arena](https://www.youtube.com/watch?v=-cq3fXDRNiI&list=PL-oJEh-N3A3Qis2H0Mi-_jaq1c5oFd2Ty&index=27)
## 26. [Criação Do Boss - Parte 2 | Arena](https://www.youtube.com/watch?v=-wRJVXuYw7k&list=PL-oJEh-N3A3Qis2H0Mi-_jaq1c5oFd2Ty&index=28)
## 27. [Criação Do Boss - Parte 3 (FINAL) | Estados do Boss](https://www.youtube.com/watch?v=0QUGQZFZS50&list=PL-oJEh-N3A3Qis2H0Mi-_jaq1c5oFd2Ty&index=29)
## 28. [Vencendo o Jogo](https://www.youtube.com/watch?v=Klx6tR3VGKo&list=PL-oJEh-N3A3Qis2H0Mi-_jaq1c5oFd2Ty&index=30)
## 29. [Criando a Tela Inicial](https://www.youtube.com/watch?v=ivQATLTLuPI&list=PL-oJEh-N3A3Qis2H0Mi-_jaq1c5oFd2Ty&index=31)
## 30. [Exportando o Projeto](https://www.youtube.com/watch?v=ddzRlePN0i8&list=PL-oJEh-N3A3Qis2H0Mi-_jaq1c5oFd2Ty&index=32)
