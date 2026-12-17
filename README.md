# Flyback AC-DC Power Adapter

Stanford EE153 (Power Electronics), Fall 2026. Design, LTspice simulation, and bench testing of the isolated, open-loop flyback stage of a phone-charger-style AC-DC adapter (20–40 V dc in, 5 V at 500 mA out), including a hand-wound, air-gapped transformer.

<p align="center">
  <img src="images/flyback-board.jpg" width="49%" alt="The flyback converter, built with copper foil tape on an FR4 board, with its parts labeled">
  <img src="images/phone-charging.jpg" width="49%" alt="The flyback converter charging a phone over USB">
</p>
<p align="center"><em>The converter, built with copper foil tape on an FR4 board (left), charging a phone over USB (right).</em></p>

<p align="center">
  <img src="images/sim-20V.png" width="49%" alt="Simulated output voltage, primary current, and drain-source voltage at 20 V input">
  <img src="images/measured-20V.png" width="49%" alt="Measured output voltage, primary current, and drain-source voltage at 20 V input">
</p>
<p align="center"><em>Simulated (LTspice, left) and measured (right) waveforms at 20 V input: output voltage V<sub>out</sub>, primary current i<sub>p</sub>, and transistor drain-source voltage v<sub>ds</sub>.</em></p>

Measured efficiency was 85–90% across 20–40 V input. The prototype charged a phone over USB, and with a rectifier front end the full AC-DC chain delivered 5.18 V (average) into a 10 Ω load.

## Paper

<a href="EE153_AC-DC_Power_Adapter_Paper.pdf"><img src="images/paper-p1.png" width="24%" alt="Paper, page 1"></a>
<a href="EE153_AC-DC_Power_Adapter_Paper.pdf"><img src="images/paper-p2.png" width="24%" alt="Paper, page 2"></a>
<a href="EE153_AC-DC_Power_Adapter_Paper.pdf"><img src="images/paper-p3.png" width="24%" alt="Paper, page 3"></a>
<a href="EE153_AC-DC_Power_Adapter_Paper.pdf"><img src="images/paper-p4.png" width="24%" alt="Paper, page 4"></a>

- [Paper: *Design and Applications of an AC-DC Power Adapter*](EE153_AC-DC_Power_Adapter_Paper.pdf) (4 pages)
- [Lab 6 report](EE153_Lab6_Flyback_Report.pdf): team lab report with simulations, transformer measurements, scope captures, and photos of the prototype
