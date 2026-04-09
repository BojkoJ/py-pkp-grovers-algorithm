# Programování Kvantových Počítačů - Cvičení 7

Notebook se zabývá Groverovým algoritmem pro kvantové vyhledávání. Algoritmus dosahuje kvadratického zrychlení oproti klasickému prohledávání neseřazené databáze - pro N položek stačí přibližně sqrt(N) kroků místo N/2. Každá iterace se skládá z aplikace oracle (označení hledaného stavu překlopením fáze) a difuzního operátoru (zesílení amplitudy označeného stavu).

## Obsah notebooku

**Úkol 1** zavádí základní stavební bloky pro 2 qubity. Pro 2 qubity (N=4) stačí jediná iterace k dosažení 100% pravděpodobnosti.

**Úkol 2** zobecňuje implementaci na libovolný cílový stav a libovolný počet qubitů. Součástí je experiment měřící závislost pravděpodobnosti úspěchu na počtu iterací - pro n=3 (N=8) je optimum u r=2 iterací, při více iteracích pravděpodobnost osciluje a klesá.

**Úkol 3** demonstruje dopad šumu na výsledky. Ideální simulátor se porovnává s depolarizačním noise modelem, který aproximuje chyby reálného hardware.

**Úkol 4** přepisuje algoritmus do Cirq (Google) a porovnává API přístup obou frameworků.

## Hlavní funkce

`oracle_11(qc)` - oracle pro hledání stavu |11>, realizovaný jednou CZ bránou.

`diffuser_2q(qc)` - difuzní operátor pro 2 qubity, sekvence H-X-CZ-X-H. Invertuje amplitudy kolem jejich průměru.

`build_oracle(qc, target)` - obecný oracle pro libovolný bitstring (např. '101'). Pomocí X bran dočasně překlopí nulové bity na jedničky, aplikuje MCZ a vrátí X brány zpět.

`diffuser_nq(qc, n)` - obecný difuzní operátor pro n qubitů. Střed tvoří MCZ realizovaný jako H + MCX + H na posledním qubitu.

`grover_iteration(qc, target)` - jedna iterace algoritmu (oracle + difuzor). Volá se opakovaně pro více iterací.

`run_grover_n3(target, r, shots)` - pomocná funkce pro experiment. Sestaví obvod s r iteracemi, spustí simulaci a vrátí výsledky měření.

## Požadavky

Python balíčky:
```
qiskit
qiskit-aer
cirq
numpy
matplotlib
pandas
```

Instalace: prvni dvě buňky notebooku spustí `pip install` automaticky.

## Spuštění

Buňky je nutné spouštět postupně od začátku - funkce definované v prvních úkolech jsou používány v pozdějších. Testováno na Python 3.10+.
