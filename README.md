# Sprawozdanie: Marudny tłumacz

## Krok 1: Przygotowanie pliku pl-7.2.json5 (Zadanie z duplikowaniem linii)
Musimy przetworzyć plik tak, aby każda linia zawierająca klucz i wartość 
Najwygodniej użyć do tego narzędzia sed:
```bash
sed -E 's/^([[:space:]]*"[^"]+":.*)$/\1\n\1/; s/^([[:space:]]*"[^"]+":.*)\n/\/\/ \1\n/' en-7.2.json5 > pl-7.2.json5
```

## Krok 2: Przygotowanie pliku pl-7.4.json5
### Zapisz nagłówek otwierający plik JSON5
```bash
echo "{" > pl-7.4.json5 
```
### Znajdź linie z en-7.4.json5, których nie ma w en-7.2.json5, sformatuj je i dopisz do pliku
```bash 
grep -Fvxf en-7.2.json5 en-7.4.json5 | grep '"' | sed -E 's/^([[:space:]]*"[^"]+":.*)$/\1\n\1/; s/^([[:space:]]*"[^"]+":.*)\n/\/\/ \1\n/' >> pl-7.4.json5
```
### Zamknij klamre pliku JSNON5
```bash
echo "}" >> pl-7.4.json5
```

## Po wykonaniu powyższych komend na Twoim pulpicie pojawią się dwa nowe pliki: pl-7.2.json5 oraz pl-7.4.json5. Możesz sprawdzić ich zawartość w terminalu wpisując:
```bash
cat pl-7.2.json5 cat pl-7.4.json5
```


