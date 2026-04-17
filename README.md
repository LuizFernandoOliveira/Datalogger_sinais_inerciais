# Datalogger_sinais_inerciais

![Status do Projeto](https://img.shields.io/badge/Status-Desenvolvimento-yellow)
![PCB](https://img.shields.io/badge/PCB-KiCad-green)

## Descrição
Diferente dos dataloggers tradicionais, esse datalogger foi desenvolvido específicamente para realizar a aquisição e armazenamento de dados inerciais de até 1kHz de ODR.

<p align="center">
  <img width="583" height="598" alt="Imagem7" src="https://github.com/user-attachments/assets/404ce782-d2e1-4709-a247-1ecb011239fb" />
</p>

---

## Descrições técnicas

- Possui um display OLED de 0,96";
- Possui a capacidade de armazenamento de dados local via microSD Card;
- Possui 4 LEDs de indição de direção de movimento;
- Possui 1 LED de propósito geral;
- Possui 1 botão de propósito geral;
- Alimentação de externa de 5V;
- Medições de dados de aceleração linear triaxial:
- Acelerômetro triaxial com saída digital e faixa de escala completa programável de ±2g, ±4g, ±8g e ±16g;
  - Conversores A/D integrados de 16 bits permitem a amostragem simultânea dos acelerômetros sem a necessidade de um multiplexador externo;
  - Corrente de operação normal do acelerômetro: 500µA;
  - Corrente no modo de baixo consumo do acelerômetro: 10µA a 1,25Hz, 20µA a 5Hz, 60µA a 20Hz, 110µA a 40Hz;
  - Detecção e sinalização de orientação;
  - Detecção de toque;
  - Interrupções programáveis ​​pelo usuário;
  - Interrupção de alta aceleração (High-G);
  - Autoteste do usuário;
- Medições de dados de aceleração angular triaxial:
  - Sensores de taxa angular (giroscópios) digitais para os eixos X, Y e Z com faixa de escala completa programável pelo usuário de ±250, ±500, ±1000 e ±2000°/seg
  - Conversores A/D integrados de 16 bits permitem a amostragem simultânea dos giroscópios;
  - Estabilidade aprimorada de polarização e sensibilidade à temperatura reduz a necessidade de calibração pelo usuário;
  - Melhor desempenho de ruído em baixa frequência;
  - Filtro passa-baixa programável digitalmente;
  - Corrente de operação do giroscópio: 3,6 mA;
  - Corrente em modo de espera: 5 µA;
  - Fator de escala de sensibilidade calibrado de fábrica.

---

## Estrutura do repositório
Os arquivos de hardware foram desenvolvidos utilizando o KiCad 9.0.
- **`.kicad_pcb`**: Layout da placa de circuito impresso (Board).
- **`.kicad_sch`**: Esquemático eletrônico do sistema (Schematic).
- **`.kicad_pro`**: Gerenciador de projeto do KiCad (Project).

---

## Autor
**Dr. Luiz Fernando Pinto de Oliveira**

*Engenheiro Eletrônico especializado em Sistemas Embarcados e Ultra-Low Power.*
- **Website:** [FAPLO](https://faplo.webnode.page/)
- **LinkedIn:** [lfpo](https://www.linkedin.com/in/lfpo/)

---

Shield: [![CC BY-NC-ND 4.0][cc-by-nc-nd-shield]][cc-by-nc-nd]

This work is licensed under a
[Creative Commons Attribution-NonCommercial-NoDerivs 4.0 International License][cc-by-nc-nd].

[![CC BY-NC-ND 4.0][cc-by-nc-nd-image]][cc-by-nc-nd]

[cc-by-nc-nd]: http://creativecommons.org/licenses/by-nc-nd/4.0/
[cc-by-nc-nd-image]: https://licensebuttons.net/l/by-nc-nd/4.0/88x31.png
[cc-by-nc-nd-shield]: https://img.shields.io/badge/License-CC%20BY--NC--ND%204.0-lightgrey.svg
