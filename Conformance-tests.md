# Uputstvo za pokretanje conformance testova

1. Klonirati repozitorijum SCore-V
2. Pozicionirati se na **SCore-V/scripts**
3. Izvrsiti komandu: **python3 run_all_tests.py <conformance_root_dir>**

   conformance_root_dir - Putanja do direktorijuma koji sadrzi testne podfoldere
 
## Svaki podfolder mora da sadrzi:
 - program.txt (IMEM init)
 - dmem.txt (DMEM init)
 - sig_values.txt (Signature bounds)