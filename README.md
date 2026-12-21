# WUTArch
Assembly language project

Projekt własnej architektury procesora z 8-bitową ścieżką danych i 16-bitową przestrzenią adresową, obejmujący CPU, model VHDL, asembler, testy oraz projekt i wykonanie PCB.

Dokumentacja robocza na podstawie `WUTArch.xlsx`. Zachowano ustalenia, propozycje oraz niedokończone fragmenty; nie stanowi jeszcze ostatecznej specyfikacji ISA.

## Spis treści

- [Rejestry i flagi](#rejestry-i-flagi)
- [Format instrukcji](#format-instrukcji)
- [Lista instrukcji](#lista-instrukcji)
- [Cykle wykonania](#cykle-wykonania)
- [Przerwania i reset](#przerwania-i-reset)
- [Maszyna stanów](#maszyna-stanów)
- [Układy logiczne serii 74](#układy-logiczne-serii-74)
- [Podział pracy](#podział-pracy)
- [Otwarte kwestie i rozbieżności](#otwarte-kwestie-i-rozbieżności)

## Rejestry i flagi

### Pierwotne założenia (Rejestry)

Zestawienie dostępu z pierwszego arkusza; szczegółową realizację rozwija kolejna tabela.

| Skrót | Rozmiar [bit] | Przeznaczenie | Dowolny zapis | Dowolny odczyt | Cel operacji ALU | Ustawianie i kasowanie pojedynczych bitów |
| --- | --- | --- | --- | --- | --- | --- |
| `A` | 8 | Akumulator - na nim przeprowadzane są wszystkie operacje arytmetyczne i logiczne | TAK | TAK | TAK | NIE |
| `X` | 8 | Rejestr adresowy X - dolny rejestr do adresowania pośredniego, rejestr generalnego przeznaczenia | TAK | TAK | NIE | NIE |
| `PC` | 16 | Program Counter - przechowuje aktualny adres wykonywanej instrukcji | Pośrednio - skokami | Pośrednio - przy przerwaniu stary adres kopiowany do pary XY | NIE | NIE |
| `STS` | 4 | Rejestr statusu - przechowuje stan procesora i flagi | NIE | Pośrednio - skokami warunkowymi | NIE | TAK |

W tym arkuszu odnotowano decyzję o rezygnacji z dodatkowego rejestru `B`, pomimo dostępnego miejsca w opcodach.

### Flagi statusu

| Skrót | Nazwa | Przeznaczenie |
| --- | --- | --- |
| `C` | Carry | Czy nastąpiło przeniesienie w trakcie operacji ADD, SUB i ROL |
| `N` | Negative | Czy wynik operacji SUB lub ROR jest ujemny |
| `Z` | Zero | Czy wynik operacji logicznej/arytmetycznej to zero (dotyczy każdej instrukcji ALU) |
| `I` | Interrupt | Czy procesor wykonuje żądanie przerwania |

### Szczegółowa realizacja (Rejestry_2)

Rejestr jawny jest bezpośrednio dostępny dla programisty, a niejawny — ukryty przed nim. `DATA` i `ADR` oznaczają zewnętrzne szyny danych i adresową; `/` jest oznaczeniem z arkusza.

| Nazwa | Mnemonik | Typ | Rozmiar [bit] | Realizacja | Odczytuje go | Zapisuje go | Dodatkowe |
| --- | --- | --- | --- | --- | --- | --- | --- |
| Status | `S, STS, SREG` | jawny | 4 | `4x ff_D` | `/` | `/` | dostęp pojedynczych bitów (flag): C, N, Z, I |
| Akumulator | `A` | jawny | 8 | `1x reg8` | `ALU, DB, X` | `ALU, DB, X` | główny rejestr roboczy |
| Indeks X | `X` | jawny | 8 | `1x count8_ud` | `DB, A, ABL` | `DB, A` | używany w trybie połowicznie indeksowanym, jako źródło dla ABL |
| Transceiver, dane | `B, DB` | niejawny | 8 | `1x transceiv8` | `DATA, OP, A, X, ADL, ADH` | `DATA, A, X` | rozdziela szynę zewnętrzną od szyny wewn. |
| OP-CODE | `OP` | niejawny | 8 | `1x reg8` | `/` | `DB` | czytany przez moduł dekodera |
| Bufor adresu dolny | `ABL` | niejawny | 8 | `1x reg8` | `ADR` | `DB, X` | zawiera dolną połowę adresu docelowego lub X |
| Bufor adresu górny | `ABH` | niejawny | 8 | `1x reg8` | `ADR` | `DB` | zawiera górną połowę adresu docelowego |
| Licznik programu dolny | `PCL` | niejawny | 8 | `1x count8` | `ADR, PCCL` | `DB, X, PCCL` | przechowuje obecny adres programu (dolna połowa) |
| Licznik programu górny | `PCH` | niejawny | 8 | `1x count8` | `ADR, PCCH` | `DB, PCCH` | przechowuje obecny adres programu (górna połowa) |
| Kopia licznika dolna | `PCCL` | niejawny | 8 | `1x reg8` | `PCL` | `PCL` | funkcja stosu o głębokości n=1 (dolna połowa) |
| Kopia licznika górna | `PCCH` | niejawny | 8 | `1x reg8` | `PCH` | `PCH` | funkcja stosu o głębokości n=1 (górna połowa) |
| Wynik ALU | `wynik, ALU` | niejawny | 8 | `2x reg4` | `A` | `/` | konstruowany przez jednostkę ALU, wyznacza N, Z |

## Format instrukcji

Według arkusza „Format Instrukcji” pierwszy bajt składa się z 6 bitów kodu operacji oraz 2 bitów wyboru źródła adresu. Numeracja bitów jest zgodna z arkuszem.

| Bajt | Bity (numeracja arkusza) | Pole | Znaczenie |
| --- | --- | --- | --- |
| 1 | 0–5 | `opcode` | Kod wykonywanej instrukcji |
| 1 | 6 | `x` | Górny bajt adresu brany z instrukcji lub rejestru X |
| 1 | 7 | `y` | Dolny bajt adresu brany z instrukcji lub rejestru Y |
| 2 | 0–7 | `H addr` | Górny bajt adresu |
| 3 | 0–7 | `L addr` | Dolny bajt adresu |

Arkusz „Cykle” opisuje trzy warianty długości instrukcji:

| Tryb adresowania | Długość [B] | Źródło adresu |
| --- | ---: | --- |
| Domyślne | 1 | Brak argumentu adresowego dla instrukcji wewnętrznych |
| Absolutne | 3 | `ADRH`, następnie `ADRL` z instrukcji |
| Połowicznie indeksowane | 2 | `ADRH` z instrukcji; `ADRL` z rejestru `X` |

Znaczenie wartości 0 i 1 bitów `x`, `y` nie jest określone w arkuszu. Opis tych pól wymaga uzgodnienia z trybem połowicznie indeksowanym.

## Lista instrukcji

Kody poniżej przedstawiono jako ciągi sześciu bitów w kolejności kolumn 0–5 z arkusza. `-` w kolumnie flag oznacza brak modyfikowanych flag. `—` oznacza brak wpisu.

### Instrukcje ALU

| Mnemonik | Opcode 0–5 | Flagi | Opis | Uwagi |
| --- | --- | --- | --- | --- |
| `ADD` | `111000` | `C Z` | `A = A + B` | wszystkie 3 ostatnie bity wybierają operację |
| `SUB` | `111001` | `N Z` | `A = A - B` | — |
| `NOT` | `111010` | `Z` | `A = ~A` | adres w instrukcji i tryb adresowania nie ma znaczenia |
| `AND` | `111011` | `Z` | `A = A & B` | — |
| `OR` | `111100` | `Z` | `A = A \| B` | — |
| `XOR` | `111101` | `Z` | `A = A ^ B` | — |
| `ROL` | `111110` | `C Z` | `A = A << 1` | adres w instrukcji i tryb adresowania nie ma znaczenia |
| `ROR` | `111111` | `N Z` | `A = A >> 1` | adres w instrukcji i tryb adresowania nie ma znaczenia |

### Instrukcje dostępu do pamięci

| Mnemonik | Opcode 0–5 | Flagi | Opis | Uwagi |
| --- | --- | --- | --- | --- |
| `LDA` | `001000` | `-` | `A <- addr` | ostatni bit w opcode może być używany jako linia r/w |
| `STA` | `001001` | `-` | `addr <- A` | a dwa pierwsze do multipleksera wyboru rejestru |
| `LDX` | `001010` | `-` | `X <- addr` | — |
| `STX` | `001011` | `-` | `addr <- X` | — |
| `LDY` | `001100` | `-` | `Y <- addr` | — |
| `STY` | `001101` | `-` | `addr <- Y` | — |
| `LDB` | `001110` | `-` | `B <- addr` | robimy B? |
| `STB` | `001111` | `-` | `addr <- B` | robimy B? |

### Instrukcje modyfikujące rejestr stanu

| Mnemonik | Opcode 0–5 | Flagi | Opis | Uwagi |
| --- | --- | --- | --- | --- |
| `CLC` | `100000` | `C` | `C = 0` | ostatni bit w opcode może być używany jako ustawiana wartość |
| `STC` | `100001` | `C` | `C  = 1` | a dwa pierwsze do multipleksera wyboru rejestru |
| `CLZ` | `100010` | `Z` | `Z = 0` | — |
| `STZ` | `100011` | `Z` | `Z = 1` | — |
| `CLN` | `100100` | `N` | `N = 0` | — |
| `STN` | `100101` | `N` | `N = 1` | — |
| `CLI` | `100110` | `I` | `I = 0` | — |
| `STI` | `100111` | `I` | `I = 1` | — |

### Instrukcje skoków

| Mnemonik | Opcode 0–5 | Flagi | Opis | Uwagi |
| --- | --- | --- | --- | --- |
| `JMC` | `000000` | `-` | `jeśli C = 1, PC <- addr` | — |
| `JMP` | `000001` | `-` | `PC <- addr` | ostatni bit oznacza czy skok jest bezwarunkowy (można pominąć multiplekser jeden) |
| `JMZ` | `000010` | `-` | `jeśli Z = 1, PC <- addr` | dwa pozostałe wybierają na podstawie którego bitu w rejestrze statusu wykonywany jest skok |
| `-` | `000011` | `-` | — | — |
| `JMN` | `000100` | `-` | `jeśli N = 1, PC <- addr` | — |
| `-` | `000101` | `-` | — | — |
| `-` | `000110` | `-` | — | — |
| `-` | `000111` | `-` | — | — |

W opisie ALU `B` oznacza operand. Nie przesądza to o istnieniu osobnego jawnego rejestru `B`. Pozycje bez mnemoniku (`-`) nie mają przypisanej instrukcji w arkuszu.

### Znaczenie bitów 0–2 w opcodzie

Poniższe wpisy pochodzą z osobnego zestawienia w arkuszu; nie są zgodne wprost ze wszystkimi kodami z tabel instrukcji.

| Wiersz (oznaczenie w arkuszu) | 6 wpisanych bitów | Opis |
| --- | --- | --- |
| 0 | `000000` | dostęp do rejestru statusu |
| 1 | `000000` | operacja wykorzystująca ALU |
| 2 | `000010` | dostęp do pamięci R/W |

### Pseudoinstrukcje

Instrukcje przewidziane w asemblerze, składane z innych instrukcji.

| Mnemonik | Planowana realizacja / uwagi |
| --- | --- |
| `NOP` | Do ustalenia |
| `CMP` | Operacje z SUB |
| `EQ` | Jak CMP |
| `MOV` | Ładowanie rejestrów do siebie nawzajem |

## Cykle wykonania

### Oznaczenia

- `LH` — zbocze narastające, `H` — stan wysoki, `HL` — zbocze opadające, `L` — stan niski. Jeden okres przebiega od `LH` przez `H`, `HL`, `L` do następnego `LH` (schemat zegara w arkuszu).
- `R` — procesor czyta pamięć, `W` — procesor zapisuje do pamięci.
- `$` — sygnał aktywowany zboczem.
- `?` — wartość nieznana, `x?` — wartość niepewna lub ulotna, `*` — wartość nieistotna. `.` — oznaczenie zachowane z arkusza; `—` — pusta komórka.
- `#` — dodatkowy znacznik bez objaśnienia w arkuszu: w adresowaniu absolutnym obejmuje wiersze z cyklu 3 i pierwszych dwóch operacji cyklu 4; w połowicznie indeksowanym — pierwsze trzy operacje cyklu 4.

Tabele zachowują kolejność operacji i wartości sygnałów z arkusza, również tam, gdzie wymagają weryfikacji. `IBUS` oznacza wewnętrzną szynę danych.

### Część wspólna wszystkich instrukcji

| Cykl | Moment | Opis | Kierunek | DATA | ADR | PC | AB | Operacje | Źródło IBUS | Cel IBUS | Dodatkowe | Sygnały |
| --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- |
| `1` | `LH` | Ustawienie PC jako adres | `R` | `OPCODE?` | `PC` | `PC` | `?` | `PC --> ADR` | `DB` | `.` | Między AB a PC wybierane jest to drugie jako adres (flipflop JK) | `$ADR_PC` |
| `1` | `H, HL, L` | Dostęp do pamięci | `R` | `OPCODE` | `PC` | `PC` | `?` | `.` | `DB` | `.` | Czas dostępu do pamięci zewnętrznej | `.` |
| `2` | `LH` | Inkrementacja PC | `R` | `OPCODE?` | `PC+1` | `PC+1` | `?` | `PC++` | `DB` | `.` | PC wskazuje teraz na kolejny bajt | `$INC_PC` |
| `2` | `LH` | Załadowanie do rejestru OPCODE | `R` | `OPCODE?` | `PC+1` | `PC+1` | `?` | `OPCODE --> OP` | `DB` | `OP` | Zapis pierwszego bajtu instrukcji (okno czasowe) | `$LD_OP` |
| `2` | `H, HL, L` | Operacja dekodera | `R` | `*` | `PC+1` | `PC+1` | `?` | `DECODER()` | `DB` | `.` | Praca dekodera na bazie OP | `.` |

### Adresowanie domyślne (1 bajt)

Instrukcje wewnętrzne: `INX`, `DEX`, `SEn`, `CLn`, `NOP` (nazewnictwo z arkusza).

| Cykl | Moment | Opis | Kierunek | DATA | ADR | PC | AB | Operacje | Źródło IBUS | Cel IBUS | Dodatkowe | Sygnały |
| --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- |
| `3 (1)` | `LH` | Wysyłanie sygnału sterującego | `R` | `*` | `*` | `*` | `*` | `X++, X--, SET(n), CLR(n)` | `DB` | `.` | Wykonanie określonej operacji; pierwsza operacja następnej instrukcji | `$INC_X, $DEC_X, $SET, $CLR, C, N, Z, I` |

### Adresowanie absolutne (3 bajty)

Część wspólna: odczyt adresu.

| Cykl | Moment | Opis | Kierunek | DATA | ADR | PC | AB | Operacje | Źródło IBUS | Cel IBUS | Dodatkowe | Sygnały |
| --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- |
| `3` | `LH, H, HL, L` | Dostęp do pamięci | `R` | `ADRH` | `PC+1` | `PC+1` | `?` | `.` | `DB` | `.` | Czas dostępu do pamięci zewnętrznej | `.` |
| `4` | `LH` | Inkrementacja PC | `R` | `ADRH?` | `PC+2` | `PC+2` | `?` | `PC++` | `DB` | `.` | PC wskazuje teraz na kolejny bajt | `$INC_PC` |
| `4` | `LH` | Załadowanie do rejestru ABH | `R` | `ADRH?` | `PC+2` | `PC+2` | `(?, ADRH)` | `ADRH --> ABH` | `DB` | `ABH` | Zapis wyższego bajtu adresu (okno czasowe) | `$LD_ABH` |
| `4` | `H, HL, L` | Dostęp do pamięci | `R` | `ADRL` | `PC+2` | `PC+2` | `(?, ADRH)` | `.` | `DB` | `.` | Czas dostępu do pamięci zewnętrznej | `$INC_PC` |
| `5` | `LH` | Inkrementacja PC | `R` | `ADRL?` | `PC+3` | `PC+3` | `(?, ADRH)` | `PC++` | `DB` | `.` | PC wskazuje teraz na kolejny bajt (tu: kolejny OPCODE) | `.` |
| `5` | `LH` | Załadowanie do rejestru ABL | `R` | `ADRL?` | `PC+3` | `PC+3` | `(ADRL, ADRH)` | `ADRL --> ABL` | `DB` | `ABL` | Zapis niższego bajtu adresu (okno czasowe) | `$LD_ABL` |
| `5` | `H, HL, L` | . | `R` | `*` | `*` | `*` | `*` | `.` | `.` | `.` | Nic | `.` |
| `6` | `LH` | Ustawienie AB jako adres | `R` | `MEM?` | `AB` | `PC+3` | `(ADRL, ADRH)` | `AB --> ADR` | `DB` | `.` | Między AB a PC wybierane jest to pierwsze jako adres | `!($ADR_PC) = $ADR_AB` |
| `6` | `LH, H, HL, L` | Dostęp do pamięci | `R` | `MEM` | `AB` | `PC+3` | `(ADRL, ADRH)` | `.` | `DB` | `.` | Czas dostępu do pamięci zewnętrznej | `.` |

### Adresowanie połowicznie indeksowane (2 bajty)

Część wspólna: odczyt adresu.

| Cykl | Moment | Opis | Kierunek | DATA | ADR | PC | AB | Operacje | Źródło IBUS | Cel IBUS | Dodatkowe | Sygnały |
| --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- |
| `3` | `LH, H, HL, L` | Dostęp do pamięci | `R` | `ADRH` | `PC+1` | `PC+1` | `?` | `.` | `DB` | `.` | Czas dostępu do pamięci zewnętrznej | `.` |
| `4` | `LH` | Inkrementacja PC | `R` | `ADRH?` | `PC+2` | `PC+2` | `?` | `PC++` | `DB` | `.` | PC wskazuje teraz na kolejny bajt | `$INC_PC` |
| `4` | `LH` | Załadowanie do rejestru ABH | `R` | `ADRH?` | `PC+2` | `PC+2` | `(?, ADRH)` | `ADRH --> ABH` | `DB` | `ABH` | Zapis wyższego bajtu adresu (okno czasowe) | `$LD_ABH` |
| `4` | `H` | Wyłączenie transceivera | `R` | `?` | `AB` | `PC+2` | `(?, ADRH)` | `.` | `.` | `.` | Dla uniknięcia kolizji szyny zewnętrznej z szyną wewnętrzną | `!(BUS_ON) = BUS_OFF` |
| `4` | `HL` | . | `R` | `*` | `*` | `*` | `*` | `.` | `.` | `.` | Nic | `.` |
| `4` | `L` | Wystawienie rejestru X | `R` | `*` | `*` | `PC+2` | `(?, ADRH)` | `.` | `X` | `.` | Wystawianie wartości rejestru X na szynę wewnętrzną | `RD_X` |
| `5` | `LH` | Załadowanie do rejestru ABL | `R` | `*` | `*` | `PC+2` | `(X, ADRH)` | `X --> ABL` | `X` | `ABL` | Zapis niższego bajtu adresu | `$LD_ABL` |
| `5` | `H` | Schowanie rejestru X | `R` | `*` | `*` | `*` | `*` | `.` | `.` | `.` | Wprowadzenie szyny wew. w stan HighZ | `!(RD_X)` |
| `5` | `HL` | Ustawienie AB jako adres | `R` | `MEM?` | `AB` | `PC+2` | `(X, ADRH)` | `AB --> ADR` | `DB` | `.` | Między AB a PC wybierane jest to pierwsze jako adres | `!($ADR_PC) = $ADR_AB` |
| `5` | `L` | Włączenie transceivera | `R` | `MEM?` | `AB` | `*` | `(X, ADRH)` | `.` | `DB` | `.` | Szyny są ze sobą połączone | `BUS_ON` |
| `6` | `LH, H, HL, L` | Dostęp do pamięci | `R` | `MEM` | `AB` | `PC+2` | `(X, ADRH)` | `.` | `DB` | `.` | Czas dostępu do pamięci zewnętrznej | `.` |

### Zapis do rejestrów LDA i LDX (3 lub 2 bajty)

Po odczycie adresu w trybie absolutnym lub połowicznie indeksowanym.

| Cykl | Moment | Opis | Kierunek | DATA | ADR | PC | AB | Operacje | Źródło IBUS | Cel IBUS | Dodatkowe | Sygnały |
| --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- |
| `7 (1)` | `LH` | Załadowanie do rejestru A lub X | `R` | `MEM?` | `*` | `*` | `(ADRL lub X, ADRH)` | `MEM --> A lub MEM --> X` | `DB` | `A lub X` | Zapis wybranego rejestru (okno czasowe); pierwsza operacja następnej instrukcji | `$LD_A lub $LD_X` |

### Zapis do pamięci STA i STX (3 lub 2 bajty)

**Szkic do przeprojektowania** — tabela kończy się na nieuzupełnionej fazie `L` cyklu 7. Zgodnie z notatką w arkuszu rejestr `A`/`X` musi pozostawać wystawiony przez cały okres zapisu; tabelę zapisu należy opracować na nowo.

| Cykl | Moment | Opis | Kierunek | DATA | ADR | PC | AB | Operacje | Źródło IBUS | Cel IBUS | Dodatkowe | Sygnały |
| --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- |
| `7` | `LH` | . | `R` | `*` | `*` | `*` | `*` | `.` | `.` | `.` | Nic | `.` |
| `7` | `H` | Wyłączenie transceivera | `R` | `?` | `AB` | `*` | `(ADRL lub X, ADRH)` | `.` | `.` | `.` | Dla wprowadzenia zmian w kierunku | `!(BUS_ON) = BUS_OFF` |
| `7` | `HL` | Zmiana kierunku transceivera na zapis | `R` | `?` | `AB` | `*` | `(ADRL lub X, ADRH)` | `.` | `.` | `.` | Po uruchomieniu transceiver będzie wystawiał dane na pamięć | `$TCV_SWITCH` |
| `7` | `L` | — | — | — | — | — | — | — | — | — | — | — |

## Przerwania i reset

Zgodnie z arkuszem „Przerwania”:

- Przerwanie może się rozpocząć wyłącznie po zakończeniu bieżącej instrukcji.
- Jeżeli na końcu instrukcji `I = 1` i linia `INT` znajduje się w stanie wysokim, procesor kopiuje `PC` do `PCC`, po czym ładuje do `PC` adres wektora przerwań.
- Jeżeli `I = 1`, ale `INT` jest w stanie niskim, lub jeżeli `I = 0`, procesor zwiększa `PC` o 1.

| Wektor | Adres |
| --- | --- |
| Reset | `0x0000` |
| Przerwania | Do ustalenia; propozycja: `0xFFFF` |

## Maszyna stanów

TODO — opis sposobu wykonywania instrukcji przez procesor pozostaje do opracowania. Szczegóły dotychczas rozpisanych operacji znajdują się w sekcji [Cykle wykonania](#cykle-wykonania).

## Układy logiczne serii 74

Robocza lista kandydatów; brak wpisu nie oznacza, że dany element nie istnieje. Oznaczenie `muxn_a` oznacza multiplekser n-wejściowy z a liniami adresowymi.

| Typ układu logicznego | Opcja #1 | Opcja #2 | Opcja #3 | Uwagi |
| --- | --- | --- | --- | --- |
| `reg4` | — | — | — | — |
| `reg8` | — | — | — | — |
| `reg16` | — | — | — | — |
| `ff_d` | `7474` | — | — | dual pos-trig 14pin \| |
| `ff_jk` | `7473` | `7478` | — | dual neg-trig 14pin \| dual neg-trig common clk+res, old 14pin \| \*check 74107, 74109, 74112, 74113, 74114\* |
| `ff_t` | — | — | — | — |
| `transceiv8` | `74245` | — | — | tri-state, two-dir, 20pin |
| `count8` | — | — | — | — |
| `count16` | — | — | — | — |
| `count_ring` | — | — | — | — |
| `mux2_1` | — | — | — | — |
| `mux4_1` | `74157` | — | — | two-to-one, tri-state out, 16pin |
| `mux4_2` | — | — | — | — |
| `mux8_1` | — | — | — | — |
| `mux8_2` | — | — | — | — |
| `mux8_3` | — | — | — | — |
| `buf2` | `74125` | `74126` | — | quad neg-lev, OE split, 14pin \| quad pos-lev, OE split, 14pin |
| `buf4` | `74244` | — | — |  dual neg-lev, 20pin |
| `buf8` | — | — | — | — |
| `buf16` | — | — | — | — |
| `and2` | `7408` | — | — | quad 14pin \|  |
| `and3` | `7411` | — | — | triple 14pin \| |
| `and4` | `7421` | — | — | dual 14pin \| |
| `or2` | `7432` | — | — | quad 14pin \|  |
| `or3` | — | — | — | — |
| `or4` | — | — | — | — |
| `not` | `7404` | — | — | hex 14pin \| |
| `nand2` | `7400` | — | — | quad 14pin \|  |
| `nand3` | `7410` | — | — | triple 14pin \| |
| `nand4` | `7420` | — | — | dual 14pin \| |
| `nor2` | `7402` | — | — | quad 14pin \|  |
| `nor3` | `7427` | — | — | triple 14pin \| |
| `nor4` | — | — | — | — |
| `xor2` | `7486` | — | — | quad 14pin \|  |
| `count4` | — | — | — | — |
| `count8` | — | — | — | — |
| `count4_ud` | — | — | — | — |
| `count8_ud` | — | — | — | — |
| `nxor2` | — | — | — | — |
| `*gal` | — | — | — | — |

Źródło wskazane w arkuszu: [74 Series IC Data Sheet Index](https://www.scribd.com/document/24942654/74-Series-IC-Data-Sheet-Index).

## Podział pracy

| Osoba | Stanowisko | Odpowiedzialność |
| --- | --- | --- |
| Aleksander Ślepowroński | Główny Planista Architektury | Zaprojektowanie właściwej architektury CPU do poziomu układów logicznych |
| Leopold Kuciński | Przewodniczący Symulacji | Napisanie funkcjonalnego i syntetyzowalnego modelu CPU w VHDL tak aby dało się na nim przetestować architekturę i asemblera |
| Karol Juszczak | Główny Programista | Napisanie asemblera oraz potem programów w nim na CPU |
| Bartosz Szumerowski | Dowodzący Testami Programowymi | Przetestowanie modelu VHDL pod kątem działania wszystkich instrukcji |
| Bartosz Szumerowski | Opiekun Dokumentacji | Zebranie całej dokumentacji projektu w całość |
| Leopold Kuciński | Dowodzący Testami Sprzętowymi | Przetestowanie fizycznego złożonego CPU |
| Aleksander Ślepowroński | Główny Planista Obwodów | Zaprojektowanie PCB |
| Aleksander Ślepowroński | Dowodzący Procesem Produkcji | Zlutowanie i złożenie CPU |

## Otwarte kwestie i rozbieżności

- `B` i `Y`: wcześniejsza lista instrukcji uwzględnia `LDB`, `STB`, `LDY`, `STY`, ale w tabeli „Rejestry_2” nie ma jawnych rejestrów `B` ani `Y`; `B` jest też aliasem niejawnego transceivera `DB`. Należy uzgodnić listę rejestrów i opcode'ów.
- Format instrukcji przypisuje wybór górnego/dolnego bajtu adresu do `X`/`Y`, a w cyklach połowicznie indeksowanych dolny bajt pochodzi z `X`.
- W pierwszym opisie `PC` odczytywany jest pośrednio poprzez parę `XY` przy przerwaniu; szczegółowy opis i arkusz przerwań przewidują kopię `PCCL`/`PCCH` (`PCC`).
- Flaga `I` jest opisana jako informacja o obsłudze żądania przerwania, natomiast warunek z arkusza „Przerwania” używa jej jako warunku przyjęcia przerwania.
- Uzgodnić modyfikację flagi `C` przez `SUB` (w tabeli flag wymieniono `SUB`, lecz tabela instrukcji wskazuje tylko `N` i `Z`).
- Uzgodnić klasy opcode'ów, nazwy instrukcji ustawiania flag (`STn` / `SEn`) oraz kody `INX`, `DEX` i realizację pseudoinstrukcji.
- Dokończyć cykle zapisu do pamięci, zweryfikować sygnały `INC_PC` w cyklach odczytu adresu i opracować cykle pozostałych instrukcji.
- Ustalić wektor przerwań i opisać powrót z przerwania, maszynę stanów oraz uzupełnić dobór układów serii 74.
