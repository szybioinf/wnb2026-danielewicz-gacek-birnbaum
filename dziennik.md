# Dziennik projektu WNB 2026

## Blok 1: Srodowisko pracy i kontrola wersji
W ramach bloku 1 skonfigurowalismy srodowisko pracy oparte o maszyne wirtualna z systemem Linux oraz narzedzia powloki Bash. Skonfigurowalismy klucze SSH i repozytorium na platformie GitHub wraz z zasadami ochrony galezi main. Przetestowalismy przeplyw pracy w zespole oparty o galezie funkcyjne, Pull Requesty oraz proces wzajemnej recenzji kodu (Code Review).

## Blok 2:
W bloku 2 połączyliśmy się z sererem obliczeniowym. Na klastrze wykonujemy obliczenia, których nie można wykonać na komputerze przenośnym. Mamy własne środowisko conda, którego używamy do przetwarzania tekstu, oraz samodzielnie stworzony plik w awk w formacie FASTA, z sondami DArT.

## Blok 3:
Wykonano:
1. Odnalezienie w NCBI, pobranie i przygotowanie do mapowania genomu referencyjnego.
2. Wyodrębnienie pliki probes.fa oraz dart_info_oline.tsv z danych DarT.
3. Indeksowanie i mapowanie BLAST
4. Przefiltrowanie wyników i pozbycie się powtórzeń, wybranie dla każdej sondy jednego dopasowania o najwyższej wartości.
5. Określono orientacje nici.

## Blok 4: 
Wykonano:
1. Wyliczono dokładną pozycję polimorfizmów SNP w genomie na podstawie współrzędnych dopasowania sond z analizy BLAST oraz pozycji wariantu z opisu DArT.
2. Dokonano korekty alleli (zamiany na zasady komplementarne) dla sond zmapowanych na nici minus, aby ujednolicić je względem nici plus genomu referencyjnego.
3. Przekształcono macierz obecności alleli z danych DArT w genotypy poszczególnych próbek w standardzie formatu VCF, a następnie połączono je z tabelą wariantów i posortowano według chromosomów oraz pozycji.
4. Wygenerowano i skompresowano plik wynikowy `final.vcf.gz`, zautomatyzowano cały proces w skrypcie `do_vcf.sh` oraz przeprowadzono pełną walidację formalną pliku VCF i kontrolę spójności wyliczonych alleli z sekwencją genomu referencyjnego.

## Blok 5
Wykonano:
1. Zbudowano działający szkielet potoku Snakemake (`Snakefile`) dla analizy danych DArT.
2. Przepisano i zweryfikowano w trybie próbnym cztery pierwsze reguły potoku odpowiedzialne za ekstrakcję sond, opisów polimorfizmów SNP, budowę bazy referencyjnej oraz mapowanie BLAST.
3. Wygenerowano graf zależności reguł obrazujący kolejność oraz możliwość równoległego wykonywania zadań.
