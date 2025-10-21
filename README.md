# Projekat iz Mašinskog učenja i Veštačke inteligencije

Ovaj repozitorijum sadrži praktične radove urađene za predmet „Mašinsko učenje i Veštačka inteligencija“ na Prirodno‑matematičkom fakultetu u Nišu (Master studije: Veštačka inteligencija i Mašinsko učenje).

## Kratak opis
- `EM_HMM.ipynb` – Implementacija i eksperimentisanje sa EM (Baum–Welch) algoritmom za skrivene Markovljeve modele (HMM): učenje parametara i evaluacija verovatnoće sekvenci.
- `SVM_Classification_covtype.ipynb` – Klasifikacija Covertype skupa podataka koristeći SVM metode: priprema podataka, treniranje, evaluacija i čuvanje modela.

## Struktura repozitorijuma
- `EM_HMM.ipynb` – notebook za EM/HMM.
- `SVM_Classification_covtype.ipynb` – notebook za SVM klasifikaciju (Covertype).
- `text_corpus.txt` – prateći tekstualni korpus (ako je korišćen u eksperimentima).


## Kako pokrenuti
1. Instalirati zavisnosti (npr. `numpy`, `pandas`, `scikit-learn`, `matplotlib`, `joblib`, i Jupyter):
   - Preporuka: kreirati virtuelno okruženje i instalirati pakete preko `pip` ili `conda`.
2. Pokrenuti Jupyter okruženje i otvoriti željeni notebook:
   - `jupyter notebook` i zatim otvoriti `EM_HMM.ipynb` ili `SVM_Classification_covtype.ipynb`.
3. Izvršiti ćelije redom (Run All) ili sekvencijalno prema uputstvima u notebook‑u.

Napomena: Za Covertype skup podataka koristi se uvoz iz `scikit-learn` (`fetch_covtype`) ili prethodno pripremljen fajl; modeli se čuvaju u folderu `artifacts/`.


