# Arca

Self-hosted spletna aplikacija za trajni arhiv borznih poslov iz Interactive Brokers (IBKR). Teče na lastnem strežniku in je namenjena enemu uporabniku.

## Opis

Arca vsak dan samodejno prenese nove posle prek IBKR Flex Web Service in jih shrani v lastno bazo. Tako podatki ostanejo pri uporabniku, ne glede na to, koliko časa jih hrani IBKR. Spletna različica mobilne aplikacije [Ratio](https://github.com/paco208/ratio).

## Funkcije

- Samodejni dnevni uvoz poslov, dividend in provizij prek Flex Web Service
- Uvoz starih izpiskov (XML ali CSV) za začetno zgodovino
- Nadzorna plošča z vrednostjo portfelja, razporeditvijo in dividendami po letih
- FIFO loti in odštevalnik do nižje davčne stopnje za vsak lot
- Simulacija prodaje in izračun davka
- Čarovnik ob prvem zagonu za vnos računa in Flex tokena

## Varnost

- V kodi ni nobenih skrivnosti, vsaka namestitev ob prvem zagonu ustvari svoj ključ
- Flex token je v bazi shranjen šifrirano
- En uporabnik, brez javne registracije
- Namenjeno dostopu prek lokalnega omrežja ali VPN-ja, ne javnemu internetu

## Tehnologije

- Laravel
- PostgreSQL
- React
- Docker

## Status

V razvoju.
