# Notatka o cudzysłowach (Bash / Ubuntu)

## 1. Tworzenie katalogu ze spacją (`mkdir`)
- Bez cudzysłowów: `mkdir nowy katalog`
- W cudzysłowach: `mkdir "nowy katalog 2"`
drwxrwxr-x 2 vboxuser vboxuser 4096 Dec 28 19:23 katalog
drwxrwxr-x 2 vboxuser vboxuser 4096 Dec 28 19:23 nowy
drwxrwxr-x 2 vboxuser vboxuser 4096 Dec 28 19:23 nowy katalog 2

## 2. Wypisanie zmiennej z `*` (`echo`)
- Bez cudzysłowów: `echo $wzorzec` -> *.txt
- W cudzysłowach: `echo "$wzorzec"` -> *.txt

## 3. Listowanie zawartości katalogu ze spacją (`ls`)
- Bez cudzysłowów: `ls moj katalog`
ls: cannot access 'moj': No such file or directory
katalog:
- W cudzysłowach: `ls "moj katalog"`
plik1.txt
plik2.txt

## 4. Wyszukiwanie wzorca `*.txt` w `grep`
- Bez cudzysłowów: `grep $wzorzec test-grep.txt`
- W cudzysłowach: `grep "$wzorzec" test-grep.txt`

## 5. Przekazanie ścieżki ze spacją do `wc -l`
- Bez cudzysłowów: `wc -l moj katalog/plik1.txt`
wc: moj: No such file or directory
wc: katalog/plik1.txt: No such file or directory
0 total
- W cudzysłowach: `wc -l "moj katalog/plik1.txt"`
0 moj katalog/plik1.txt
