1. Opis zadania
Zbudowanie powtarzalnego potoku snakemake, który z genomu referencyjnego łubinu wąskolistnego oraz surowego pliku DArT, stworzy poprawny plik końcowy z genotypami próbek oraz sprawdzi wynik. 

2. Dane wejściowe
- plik DArT_SNP.csv
- numer złożenia genomu: 4215042
- polecenia pobrania: find_biosample.py get_genome.sh

3. Instrukcja uruchomienia
Pobierz repozytorium z serwera:
git clone https://github.com/szybioinf/wnb2026-danielewicz-gacek-birnbaum.git
Skopiuj katalog na serwer:
scp -r projekt bem2:~/
Wejdź na serwer i wejdź w sesje interaktywną: 
sub-interactive
Załaduj mambę i środowisko:
module load Mamba/23.11.0-0
mamba env create -f snakemake-env.yml
mamba activate snakemake-env
snakemake --version
Wejdź do katalogu projekt i przeprowadź próbę snakemake na sucho:
snakemake -n -p
Uruchom snakemake:
snakemake --use-conda -c 4

4. Schemat potoku
snakemake --rulegraph | dot -Tpng > reguly.png

5. Tabela liczb
Liczba sekwencji na każdym etapie:
| sonda wejściowa | 2008 |
| sonda z trafieniem | 1984 |
| trafienia po filtrze | 1616 |
| sondy po wyborze najlepszego | 1543 |
| rozkład orientacji | 810 (+), 733(-) |

6. Wynik walidacji
grep -c '^##' final.vcf
4

grep -vc '^#' final.vcf
1543

awk -F'\t' '!/^#/ { print NF }' final.vcf | sort -u
103

grep -v '^#' final.vcf | cut -f3 | sort | uniq -d | wc -l
0

bcftools view final.vcf > /dev/null && echo "Plik poprawny formalnie"
[W::vcf_parse] Contig 'CM007361.1' is not defined in the header. (Quick workaround: index the file with tabix.)
(…)
[W::vcf_parse] Contig 'MLAU01054502.1' is not defined in the header. (Quick workaround: index the file with tabix.)
[W::vcf_parse] Missing headers may cause later processing to fail
Plik poprawny formalnie

bcftools stats final.vcf | head -40
[W::vcf_parse] Contig 'CM007361.1' is not defined in the header. (Quick workaround: index the file with tabix.)
(…)
# This file was produced by bcftools stats (1.25+htslib-1.25) and can be plotted using plot-vcfstats.
# The command line was: bcftools stats  final.vcf
#
# Definition of sets:
# ID    [2]id   [3]tab-separated file names
ID      0       final.vcf
# SN, Summary numbers:
#   number of records   .. number of data rows in the VCF
#   number of no-ALTs   .. reference-only sites, ALT is either "." or identical to REF
#   number of SNPs      .. number of rows with a SNP
#   number of MNPs      .. number of rows with a MNP, such as CC>TT
#   number of indels    .. number of rows with an indel
#   number of others    .. number of rows with other type, for example a symbolic allele or
#                          a complex substitution, such as ACT>TCGA
#   number of multiallelic sites     .. number of rows with multiple alternate alleles
#   number of multiallelic SNP sites .. number of rows with multiple alternate alleles, all SNPs
#
#   Note that rows containing multiple types will be counted multiple times, in each
#   counter. For example, a row with a SNP and an indel increments both the SNP and
#   the indel counter.
#
# SN    [2]id   [3]key  [4]value
SN      0       number of samples:      94
SN      0       number of records:      1543
SN      0       number of no-ALTs:      0
SN      0       number of SNPs: 1543
SN      0       number of MNPs: 0
SN      0       number of indels:       0
SN      0       number of others:       0
SN      0       number of multiallelic sites:   0
SN      0       number of multiallelic SNP sites:       0
# TSTV, transitions/transversions
#   - transitions, see https://en.wikipedia.org/wiki/Transition_(genetics)
#   - transversions, see https://en.wikipedia.org/wiki/Transversion
# TSTV  [2]id   [3]ts   [4]tv   [5]ts/tv        [6]ts (1st ALT)     [7]tv (1st ALT) [8]ts/tv (1st ALT)
TSTV    0       971     572     1.70    971     572     1.70
# SiS, Singleton stats:
#   - allele count, i.e. the number of singleton genotypes (AC=1)
#   - number of transitions, see above
#   - number of transversions, see above

samtools faidx blok3/genome.fa

paste <(tail -n +2 step2_core_rc.tsv | cut -f1-5) zasady.txt \
| awk -F'\t' '
	{
	 g = toupper($6)
	 r = toupper($4)
	 a = toupper($5)
	 if (g == r) eq_ref++
	 else if (g == a) eq_alt++
	 else poza++
	}
	END {
	 n = eq_ref + eq_alt + poza
	 print "genom = DArT REF:", eq_ref+0
	 print "genom = DArT ALT:", eq_alt+0
	 print "poza {REF,ALT}: ", poza+0
	 printf "spójnych (REF lub ALT): %.1f%%\n", 100*(eq_ref+eq_alt)/n
	}'
genom = DArT REF: 760
genom = DArT ALT: 780
poza {REF,ALT}:  3
spójnych (REF lub ALT): 99.8%

Ćwiczenie 4.3

 cut -f2- dart_genotypes.tsv | tail -n +2 | tr '\t' '\n' | sort | uniq -c
   2462 ./.
  96784 0/0
  12907 0/1
  76599 1/1

cut -f2- test_dart_genotypes.tsv | tail -n +2 | tr '\t' '\n' | sort | uniq -c
  22555 ./.
  96784 0/0
  12907 0/1
  76599 1/1

Błąd nie powoduje żadnego komunikatu, ponieważ awk traktuje przecinki w cudzysłowie jako zwykłe separatory pól, które są w 13 polach liczbowych w pliku. Dane przed właściwymi genotypami pasują tylko do else, więc mamy sporo dodatkowych genotypów ./.. 

Ćwiczenie 4.4

Wyniki dla step2_core_rc.tsv:
genom = DArT REF: 760
genom = DArT ALT: 780
poza {REF,ALT}:  3
spójnych (REF lub ALT): 99.8%

Wyniki dla step1_core.tsv:
genom = DArT REF: 478
genom = DArT ALT: 475
poza {REF,ALT}:  590
spójnych (REF lub ALT): 61.8%

Odsetek poza po korekcie spadł, ponieważ odwróciliśmy litery sond na nici minus, aby można je było porównać z genomem. Gdybyśmy nie skorygowali nici, nie dało by się porównać liter sond na nici minus z sekwencją referencyjną.

7. Opis rozszerzenia
Wybrane rozszerzenie: 9.Kompresja VCF.
Kompresja za pomocą bcftools view -Oz pozwala na zmniejszenie rozmiaru pliku wynikowego, tworząc kompresję blokową, co jest przydatne pod kątem przechowywania lub wrzucania do repozytorium. Zbudowanie dla skompresowanego pliku indeksu Tabix (bcftools index -t) pozwala na szybkie wyciąganie wariantów tylko z wybranego chromosomu lub zakresu pozycji bez konieczności wczytywania całego pliku. Jest to przydatne przy analizach, w których nie potrzebujemy czytać całego pliku linijka po linijce. 

8. Decyzje analityczne 
Progi:
Próg 90% jest zbyt łagodny — przepuszcza zbyt wiele niespecyficznych lub słabo dopasowanych trafień (1665 rekordów). Z kolei wyśrubowanie progu do 99% działa zbyt restrykcyjnie: nie zostawia praktycznie żadnego bufora na drobne błędy sekwencjonowania czy dodatkową zmienność w sondzie, przez co liczba dopasowań spada niemal o połowę (do 774). Wybór 96% stanowi najlepszy kompromis: dopuszcza maksymalnie około 2 niezgodności na 69 nukleotydów sondy, a jednocześnie zachowuje rozsądną liczbę dopasowań (1616) do dalszej analizy.
Wielokrotne mapowanie:
Wielokrotne mapowania zdarzają się, gdy sonda DArT pasuje do więcej niż jednego miejsca w genomie (np. w regionach powtarzalnych lub zduplikowanych). Zamiast powielać ten sam marker w pliku VCF albo odrzucać wszystkie takie sondy, wybieramy jedno najlepsze dopasowanie według bitscore — dzięki czemu zachowujemy więcej markerów i unikamy duplikatów w VCF, przyjmując kompromis, że nie mamy 100% pewności co do dokładnej lokalizacji.
Scaffoldy:
W potoku nie wycinamy osobno tylko chromosomów ani nie odrzucamy sztucznie scaffoldów — baza BLAST powstaje z całego pobranego genomu referencyjnego, a nazwa dopasowanej sekwencji trafia bezpośrednio do kolumny CHROM w pliku VCF. Dzięki temu nie tracimy markerów, które dobrze mapują się na krótsze lub nieprzypisane jeszcze fragmenty genomu (scaffoldy), ale przy interpretacji wyników pamiętamy, że wariant na scaffoldzie ma pozycję w obrębie tego konkretnego fragmentu, a nie przypisanego numeru chromosomu.

9. Podział pracy:
Podzieliliśmy pracę nad projektem w sposób następujący: 
- etapy 3 i 4 dotyczące filtrowania trafień, wyboru najlepszego
dopasowania, orientacja nici oraz pozycji genomowej SNP - Alina Gacek
- etapy 5 i 6 dotyczące korekty alleli dla nici minus oraz konwersji macierzy DArT na genotypy - Szymon Danielewicz
- etapy 7 i 8 dotyczące złączenia, sortowanie i zapisu VCF oraz walidacji i raportu z liczbami na każdym etapie - Dorota Birnbaum.
