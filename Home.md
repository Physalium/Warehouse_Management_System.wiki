# Dodawanie nowych commitów
Zmieniamy branch na branch **develop** (ważny punkt bo branch który tworzymy domyślnie bazuje (cały kod jest kopiowany) na branchu na którym obecnie jesteśmy )

Tworzymy nowy branch i przełączamy się na niego jednocześnie komendą: `git checkout -b (nazwa_brancha)`
***

* `git checkout (nazwa)` - zmiana obecnego brancha na inny branch
* `git branch (nazwa)` - stworzenie brancha
* `git branch -d (nazwa)` - usunięcie brancha (jak już pull request przejdzie to *sprzątamy* po sobie)
### Pushując commit z nowo stworzonego brancha należy użyć `git push -u origin (nazwa)`, gdzie (nazwa) to nazwa brancha, modyfikator -u jest wymagany tylko za pierwszym razem żeby wskazać branch w remote do którego pushujemy
##### Gdy już zrobimy to co chcieliśmy to wszystkie commity będziemy mergować do brancha **develop** za pomocą **pull requesta**
