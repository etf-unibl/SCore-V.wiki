# Uputstvo za pokretanje conformance testova

### Preduslovi

- Testovi se moraju pokretati u linux okruzenju
- Potrebno je instalirati NVC kompajler

### Uputstvo za instalaciju NVC VHDL simulatora na Ubuntu 22.04

1. Azuriranje sistema:
```bash
sudo apt update && sudo apt upgrade -y
```

2. Instalacija zavisnosti:
```bash
sudo apt install build-essential automake autoconf \
  libffi-dev pkg-config zlib1g-dev flex llvm-dev libzstd-dev -y
```

3. Kloniranje repozitorija (pozicionirati se u zeljeni direktorijum):
```bash
git clone https://github.com/nickg/nvc.git
```

4. Pozicionirati se u glavni direktorijum kloniranog repozitorijuma:
```bash
cd nvc
```

5. Generisanje build fajlova:
```bash
./autogen.sh
```

6. Konfiguracija i kompajliranje:
```bash
mkdir build && cd build
../configure
make -j$(nproc)
```

7. Instalacija:
```bash
sudo make install
```

8. Provjera instalacije:
```bash
nvc --version
```


## Automatizovano pokretanje svih conformance testova

1. Klonirati repozitorijum SCore-V
2. Pozicionirati se na **SCore-V/scripts**
3. Izvrsiti komandu: 
```bash 
python3 run_all_tests.py <conformance_root_dir>
```

   conformance_root_dir - Putanja do glavnog direktorijuma koji sadrzi testne podfoldere
 
### Svaki podfolder mora da sadrzi:
 - program.txt (IMEM init)
 - dmem.txt (DMEM init)
 - sig_values.txt (Signature bounds)

### Opis nacina na koji se izvrsavaju automatizovani conformance testovi

 - Conformance testovi se pokrecu pomocu skripte **run_all_tests.py**
 - Skripta prolazi kroz sve podfoldere glavnog direktorijuma
 - U svakom podfolderu detektuje potrebne inicijalne fajlove i automatski pokrece skriptu _run_nvc.py_ za svaki pojedinacni testni slucaj
 - Unutar _run_nvc.py_ skripte se izvrsava _score_v_signature_tb.vhd_ sa podacima o memoriji koji se nalaze unutar odgovarajuceg podfoldera
 - Rezultat izvrsavanja se smjesta u odgovarajuci podfolder kao _.signature_ fajl

