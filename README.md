# Circuito de Carregamento TP4056 com Proteção

Projeto desenvolvido com fins de aprendizado e prática no **KiCad**, baseado nos módulos comerciais de carregamento de baterias de lítio (Li-Ion / LiPo) de 1 célula.

Além do estudo, o projeto é compartilhado para ser utilizado como um **bloco reutilizável** caso alguém queira integrar este circuito em um projeto maior sem precisar desenhá-lo do zero.

## Visualização 3D

<!-- Arraste e solte o vídeo kicad_board_rotation_converted.mp4 aqui pelo editor do GitHub -->
<video src="Media/kicad_board_rotation_converted.mp4" controls width="100%"></video>

https://github.com/user-attachments/assets/03e30ea9-3da4-4318-8183-9fa3892cc442


## Sobre o Circuito

A placa reproduz a topologia clássica de um carregador linear com circuito de proteção integrado contra sobrecarga, descarga excessiva e sobrecorrente:

* **Carregador (`U1`):** `TP4056-42-ESOP8` — realiza o carregamento da bateria com corrente programada em aproximadamente $1\ \text{A}$ (definida pelo resistor `R3` de $1.2\ \text{k}\Omega$).
* **Proteção (`U2` + `Q1`):** CI de proteção `DW01A` atuando em conjunto com o MOSFET duplo `FS8205A`.
* **Sinalização:** LEDs indicadores de status de carregamento (`D1` vermelho — `CHRG`) e carga concluída/standby (`D2` azul — `STDBY`).

## Esquemático

![Esquemático da Placa de Carregamento TP4056](Media/Placa%20carregamento%204056%20esquematico.PNG)

## Ferramenta Utilizada

* [KiCad](https://www.kicad.org/)
