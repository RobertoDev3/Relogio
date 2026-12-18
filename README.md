# Relógio

[![Relógio](docs/capa.png)](https://robertodev3.github.io/Relogio)

[![Ver o site no ar](https://img.shields.io/badge/ver_o_site_no_ar-robertodev3.github.io%2FRelogio-C450C0?style=for-the-badge&logo=github&logoColor=white&labelColor=050404)](https://robertodev3.github.io/Relogio)

Um relógio analógico que mostra a hora do seu computador. Fiz em 2023 para entender como girar elementos com CSS e controlar essa rotação pelo JavaScript.

- Ponteiros de horas, minutos e segundos atualizados a cada segundo.
- Os ponteiros de minutos e horas andam aos poucos, levando em conta os segundos e os minutos, em vez de pular de uma vez.
- Os números de 1 a 12 são posicionados só com rotação, cada um com seu ângulo numa variável CSS.

O JavaScript calcula quanto de uma volta cada ponteiro já percorreu e grava o ângulo na variável `--rotation`; o CSS usa esse valor no `transform: rotate()`.

## Stack

HTML, CSS e JavaScript puro, sem bibliotecas.

## Rodando localmente

Baixe ou clone o repositório e abra o `index.html` no navegador. Não tem build nem dependências para instalar.

---

Feito por [Roberto](https://github.com/RobertoDev3).
