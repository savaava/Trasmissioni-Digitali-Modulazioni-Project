# Trasmissioni Digitali - Modulazioni

Questo progetto contiene codice MATLAB e documentazione LaTeX per la simulazione e l’analisi di tecniche di modulazione digitale, con particolare attenzione agli effetti del rumore, fading e tecniche di diversità.

## Struttura del progetto

- **source/**: Codice MATLAB
  - `proj_main.m`: Script principale. Permette di simulare la trasmissione digitale scegliendo la modulazione (PAM, PPM, PSK, QAM), il numero di bit, SNR, numero di prove Monte Carlo, presenza di fading e numero di ritrasmissioni (diversità).
  - `proj_PAM_generator.m`, `proj_PPM_generator.m`, `proj_PSK_generator.m`, `proj_QAM_generator.m`: Generano le costellazioni dei segnali per le diverse modulazioni.
  - `proj_estimate_Pe.m`: Calcola la probabilità di errore senza fading.
  - `proj_estimate_Pe_Fading.m`: Calcola la probabilità di errore con fading.
  - `proj_estimate_Pe_diversity.m`: Calcola la probabilità di errore con fading e tecnica di diversità (ritrasmissioni).
  - `myexprnd.m`: Genera numeri casuali secondo una distribuzione esponenziale (usato per simulare il fading).
- **DocumentazioneLaTex/**: Documentazione LaTeX
  - `progettoTrasmissioneDigitale.tex`: Documento principale, include descrizione delle costellazioni, risultati delle simulazioni e grafici.
  - `images/`: Grafici e immagini generati dalle simulazioni MATLAB.

## Funzionamento

1. **Simulazione**: Esegui `proj_main.m` specificando i parametri richiesti. Il codice genera le costellazioni, simula la trasmissione, calcola la probabilità di errore per diversi SNR, con e senza fading e con tecniche di diversità.
2. **Documentazione**: Compila il file LaTeX per ottenere la relazione, includendo i grafici generati.

### Parametri principali di `proj_main.m`
- `Str`: Tipo di modulazione ('PAM', 'PPM', 'PSK', 'QAM')
- `k`: Numero di bit da trasmettere
- `SNRdB`: Rapporto segnale/rumore in dB
- `MC`: Numero di prove Monte Carlo
- `flag`: 1 per simulare il fading, 0 per simulazione senza fading
- `L`: Numero di ritrasmissioni (diversità, valido solo se `flag=1`)

## Requisiti

- MATLAB (consigliato R2020a o superiore)
- Compilatore LaTeX (TeX Live, MikTeX)

## Output

- Grafici delle costellazioni e delle prestazioni (probabilità di errore vs SNR)
- Documentazione PDF generata da LaTeX

## Autori

- Francesco Musto
- Andrea Savastano
- Mario Zito