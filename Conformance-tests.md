# Uputstvo za pokretanje conformance testova

### Preduslovi

- Testovi se moraju pokretati u linux okruzenju
- Potrebno je instalirati NVC kompajler i to je moguce uraditi komandom **sudo apt nvc**

## 1. Automatizovano pokretanje svih conformance testova

1. Klonirati repozitorijum SCore-V
2. Pozicionirati se na **SCore-V/scripts**
3. Izvrsiti komandu: **python3 run_all_tests.py <conformance_root_dir>**

   conformance_root_dir - Putanja do glavnog direktorijuma koji sadrzi testne podfoldere
 
### Svaki podfolder mora da sadrzi:
 - program.txt (IMEM init)
 - dmem.txt (DMEM init)
 - sig_values.txt (Signature bounds)

### Opis nacina na koji se izvrsavaju automatizovani conformance testovi

 - Conformance testovi se pokrecu pomocu skripte **run_all_tests.py**
 - Skripta prolazi kroz sve podfoldere glavnog direktorijuma
 - U svakom podfolderu detektuje potrebne inicijalne fajlove i automatski pokrece skriptu run_nvc.py za svaki pojedinacni testni slucaj

