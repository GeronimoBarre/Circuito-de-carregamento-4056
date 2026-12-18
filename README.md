# Circuito de Carregamento TP4056 com Proteção

Projeto desenvolvido com fins de aprendizado e prática no **KiCad**, baseado nos módulos comerciais de carregamento de baterias de lítio (Li-Ion / LiPo) de 1 célula.

## Visualização 3D

<p align="center">
  <video src="Media/kicad_board_rotation_converted.mp4" width="600" autoplay loop muted playsinline>
    Seu navegador não suporta a reprodução do vídeo. Você pode acessá-lo diretamente <a href="Media/kicad_board_rotation_converted.mp4">aqui</a>.
  </video>
</p>

## Sobre o Circuito

A placa reproduz a topologia clássica de um carregador linear com circuito de proteção integrado contra sobrecarga, descarga excessiva e sobrecorrente:

* **Carregador (`U1`):** `TP4056-42-ESOP8` — realiza o carregamento da bateria com corrente programada em aproximadamente $1\ \text{A}$ (definida pelo resistor `R3` de $1.2\ \text{k}\Omega$).
* **Proteção (`U2` + `Q1`):** CI de proteção `DW01A` atuando em conjunto com o MOSFET duplo `FS8205A`.
* **Sinalização:** LEDs indicadores de status de carregamento (`D1` vermelho — `CHRG`) e carga concluída/standby (`D2` azul — `STDBY`).

## Esquemático

![Esquemático da placa de carregamento TP4056](Media/Placa%20carregamento%204056%20esquematico.PNG)

## Ferramenta Utilizada

* [KiCad](https://www.kicad.org/)