---
lang: it
documentclass: article
papersize: a4
fontsize: 11pt
geometry: "top=2.0cm,bottom=2.3cm,left=2.15cm,right=2.15cm,footskip=0.9cm"
title-meta: "Bilancio 2026. Rapporto sugli indicatori"
author-meta: "La rivoluzione silenziosa"
header-includes: |
  \input{build/preambolo.tex}
  \AtBeginDocument{\hyphenpenalty=10000}
  \usetikzlibrary{arrows.meta}
  \usepackage{pgfplots}\pgfplotsset{compat=1.18}
  \pgfkeys{/pgf/number format/.cd,use comma,1000 sep={.}}
  \definecolor{ocra}{HTML}{D69E2E}\definecolor{neutro}{HTML}{D8CFC2}
  \pgfplotsset{rs/.style={axis lines*=left,axis line style={black!35},tick style={black!35},tick label style={font=\footnotesize,text=terrascura},label style={font=\footnotesize,text=terrascura},legend style={draw=none,fill=none,font=\footnotesize,text=terrascura},legend cell align=left,every node near coord/.append style={font=\scriptsize,text=terrascura}}}
  \pgfplotsset{rslab/.style={point meta=explicit symbolic,nodes near coords={\pgfplotspointmeta}}}
  \pgfplotsset{rsbarre/.style={rs,xbar,bar width=8.5pt,axis x line=none,axis y line*=left,y axis line style={black!35},ytick=data,y dir=reverse,enlarge y limits={abs=0.6},yticklabel style={font=\footnotesize,text=terrascura,align=right,text width=5.2cm},nodes near coords,nodes near coords align={right}}}
  \IfFileExists{footnotehyper.sty}{\usepackage{footnotehyper}}{\usepackage{footnote}}
  \makesavenoteenv{boxda}\makesavenoteenv{boxlimite}
  \AtBeginEnvironment{boxlimite}{\tcbset{unbreakable}}
  \BeforeBeginEnvironment{boxda}{\Needspace{7\baselineskip}}\BeforeBeginEnvironment{boxlimite}{\Needspace{6\baselineskip}}
  \makeatletter\patchcmd{\tcb@vbox}{\def\@mpfn{mpfootnote}}{\def\@mpfn{footnote}}{}{}\patchcmd{\tcb@vbox}{\def\thempfn{\thempfootnote}}{\def\thempfn{\thefootnote}}{}{}\makeatother
---

<!--
«Bilancio 2026. Le dieci richieste del capitalismo in Italia. Rapporto sugli indicatori» — La rivoluzione silenziosa.
Questo file è il sorgente del PDF. Servono pandoc 3.x e XeLaTeX (TeX Live, con pgfplots). Estrarre l'archivio
LIBRO/La-rivoluzione-silenziosa-libro-sorgenti.zip, copiare questo file dentro la cartella estratta e, da quella cartella, lanciare:
pandoc Bilancio-2026.md --pdf-engine=xelatex --lua-filter=build/riquadri.lua -o Bilancio-2026.pdf
Le figure sono disegnate dentro questo file (TikZ e pgfplots): non servono altri file oltre all'archivio.
-->

```{=latex}
\thispagestyle{empty}
\begin{tikzpicture}[remember picture, overlay]
\fill[terrascura] (current page.south west) rectangle (current page.north east);
\fill[carta] ([yshift=-5.2cm]current page.north) circle (2.6cm);
\node at ([yshift=-5.2cm]current page.north) {\includegraphics[width=4.7cm]{fig/simbolo.png}};
\node[anchor=north, align=center, text width=17cm] at ([yshift=-8.9cm]current page.north) {\anton\fontsize{13}{16}\selectfont\color{oro}LA RIVOLUZIONE SILENZIOSA};
\node[anchor=north, align=center, text width=18cm] at ([yshift=-10.0cm]current page.north) {\anton\fontsize{66}{68}\selectfont\color{carta}BILANCIO\\2026};
\node[anchor=north, align=center, text width=14.2cm] at ([yshift=-15.6cm]current page.north) {\lexlight\fontsize{15.5}{21}\selectfont\color{carta}Le dieci richieste del capitalismo in Italia\\Rapporto sugli indicatori dell'anno};
\node[anchor=north, align=center, text width=14.5cm] at ([yshift=-19.6cm]current page.north) {\lexmedium\fontsize{10.5}{15.5}\selectfont\color{oro}tempo \textbullet{} proprietà \textbullet{} consumi \textbullet{} credito \textbullet{} abitazione\\cura \textbullet{} dati \textbullet{} desideri \textbullet{} norme \textbullet{} filiere};
\node[anchor=south, align=center, text width=15cm] at ([yshift=2.1cm]current page.south) {\lexlight\fontsize{10}{13}\selectfont\color{menta}Dati riferiti al 2026, con il periodo indicato per ogni valore};
\end{tikzpicture}
\null
\clearpage
\tableofcontents
\clearpage
```

# Sintesi

Il rapporto misura, con dati riferiti al 2026, dieci dimensioni attraverso cui il funzionamento dell'economia capitalistica in Italia si traduce in richieste rivolte a chi vive del proprio lavoro: tempo, proprietà, consumi, risparmio e credito, abitazione, lavoro di cura, dati e attenzione, desideri, norme, filiere produttive. È il quadro delle «dieci richieste» de *La rivoluzione silenziosa*, presentato nel capitolo 1. Si usano solo dati del 2026: dove l'anno non è concluso si usa il periodo più lungo già pubblicato, indicato per ogni valore. Le grandezze per cui non esiste ancora alcun dato 2026, nemmeno parziale, sono elencate nell'Appendice A e non entrano nell'analisi.

**Risultati principali.**

1. **Tempo.** Dal secondo trimestre le retribuzioni contrattuali orarie crescono meno dei prezzi: +2,5% contro +3,0% dell'indice armonizzato (IPCA) nella media del trimestre, +2,5% contro +4,2% a settembre; a novembre l'IPCA è al +5,6%. Fra gennaio e ottobre le denunce di infortunio mortale in occasione di lavoro sono 673 (+3,2%) e quelle di malattia professionale 94.394 (+15,8%).
2. **Proprietà.** Nel primo trimestre il 10% più ricco delle famiglie detiene il 60,4% della ricchezza netta, la metà meno ricca il 7,3%. A ottobre il 78,3% degli occupati è lavoratore dipendente.
3. **Consumi.** A ottobre le vendite al dettaglio crescono in valore (+0,9%) e diminuiscono in volume (−1,6%). A novembre l'inflazione (NIC) è al 5,4%, trainata dai beni energetici.
4. **Risparmio, credito e azzardo.** A ottobre il conto corrente rende in media lo 0,40%, mentre il credito al consumo costa il 10,8% (TAEG). Le cinque maggiori banche registrano oltre 22,5 miliardi di utili nei primi nove mesi. Il gioco d'azzardo raccoglie 127,8 miliardi nello stesso periodo, con una perdita netta dei giocatori di 15,6 miliardi.
5. **Abitazione.** Nel terzo trimestre l'affitto medio richiesto è di 22,4 euro al metro quadro a Milano e di 14,6 nella media nazionale; il centro storico di Venezia scende a circa 47.000 residenti.
6. **Cura.** Il tasso di occupazione è del 54,2% per le donne (38% nel Mezzogiorno) e del 71,8% per gli uomini. La copertura dei nidi sale al 37%, in larga parte per il calo delle nascite; Campania e Sicilia resterebbero al 25% anche a progetti PNRR conclusi. La spesa sanitaria pubblica è al 6,14% del PIL, contro il 6,27% del 2022.
7. **Dati e attenzione.** La pubblicità sul web cresce (+3,3%) mentre cala sulla stampa, alla radio e in televisione. Il Garante della privacy ferma la schedatura dei lavoratori in un grande centro logistico e un sistema di intelligenza artificiale che stimava lo stress dei dipendenti; la Commissione europea impone a Meta di riaprire WhatsApp agli assistenti di intelligenza artificiale concorrenti.
8. **Desideri.** Club di Serie A espongono marchi legati alle scommesse presentati come «siti di informazione», nonostante il divieto di pubblicità dell'azzardo. La pubblicità del settore finanziario e assicurativo cresce del 36,3%. Il 35,2% dei giovani fra 18 e 34 anni riferisce ansia o depressione.
9. **Norme.** Il decreto sul «salario giusto» non fissa una soglia oraria minima. La legge di bilancio per il 2027 (26 miliardi), approvata in via definitiva il 29 dicembre, chiede a banche e assicurazioni fra 5 e 6 miliardi nel 2027, in parte come anticipo recuperabile negli anni successivi, ed estende il regime forfettario degli autonomi fino a 100.000 euro di ricavi. Al referendum costituzionale di marzo l'affluenza è del 58,9%.
10. **Filiere.** Nei campi della provincia di Latina un bracciante sfruttato percepisce circa 5 euro l'ora, contro circa 9 previsti dal contratto. La Cina fornisce il 15,6% delle importazioni italiane del sistema moda nei primi otto mesi.

**Lettura d'insieme.** Nel quadro analitico adottato, gli indicatori del 2026 descrivono una perdita di potere d'acquisto orario del lavoro dipendente, accompagnata da una concentrazione stabile della proprietà e da redditi elevati per il settore finanziario e per l'azzardo. Nello stesso anno si osservano interventi normativi e giudiziari che vanno in direzione opposta: sul lavoro tramite piattaforme, sulla riparazione dei beni, sul trattamento dei dati dei lavoratori, sullo sfruttamento nelle filiere. Questa lettura è un'interpretazione ed è discussa, con le letture alternative e i limiti dello studio, nel capitolo 4.

| Dimensione | Indicatore | Valore | Periodo | Confronto | Fonte |
|:-----------|:------------------------------------|:------------|:-----------|:---------------------|:-----------|
| Tempo | Retribuzioni contrattuali orarie, variazione annua | +2,5% | settembre | IPCA +4,2% | Istat |
| Tempo | Denunce di infortunio mortale in occasione di lavoro | 673 | gen.-ott. | +3,2% | INAIL |
| Tempo | Denunce di malattia professionale | 94.394 | gen.-ott. | +15,8% | INAIL |
| Tempo | Tasso di disoccupazione | 6,5% | ottobre | giovani 15-24 anni 21,8% | Istat |
| Proprietà | Quota della ricchezza netta del 10% più ricco | 60,4% | I trim. | metà meno ricca 7,3% | Banca d'Italia |
| Proprietà | Dipendenti sul totale degli occupati | 78,3% | ottobre | | Istat (elab.) |
| Consumi | Inflazione (NIC), variazione annua | +5,4% | novembre | media acquisita 2026 +3,3% | Istat |
| Consumi | Vendite al dettaglio in volume, variazione annua | −1,6% | ottobre | in valore +0,9% | Istat |
| Credito | Tasso medio sui conti correnti | 0,40% | ottobre | prestiti 4,28% | ABI |
| Credito | TAEG dei nuovi prestiti al consumo | 10,8% | ottobre | | Banca d'Italia |
| Credito | Utili netti delle cinque maggiori banche | > 22,5 mld € | gen.-set. | | First Cisl |
| Credito | Raccolta del gioco d'azzardo | 127,8 mld € | gen.-set. | perdita netta 15,6 mld € | MEF |
| Abitazione | Affitto medio richiesto a Milano | 22,4 €/m² | III trim. | Italia 14,6 €/m² | idealista |
| Cura | Tasso di occupazione delle donne, 15-64 anni | 54,2% | III trim. | uomini 71,8% | Istat |
| Cura | Posti nei nidi ogni 100 bambini sotto i 3 anni | 37 | 2026 | 28 nel 2019 | OCPI |
| Cura | Spesa sanitaria pubblica sul PIL | 6,14% | 2026 | 6,27% nel 2022 | Gimbe |
| Dati | Investimenti pubblicitari sul web, variazione | +3,3% | gen.-ott. | quotidiani −8,6% | Nielsen |
| Desideri | Pubblicità di finanza e assicurazioni, variazione | +36,3% | gen.-ott. | totale mercato +0,4% | Nielsen |
| Norme | Contributo chiesto a banche e assicurazioni (legge di bilancio 2027) | 5-6 mld € | 2027 | in parte anticipo recuperabile | Il Post; Equita |
| Filiere | Paga oraria di un bracciante sfruttato, Latina | circa 5 € | 2026 | contratto circa 9 € | Eurispes |
| Filiere | Quota della Cina sulle importazioni del sistema moda | 15,6% | gen.-ago. | 4,52 mld € | MAECI |

Table: Quadro di sintesi degli indicatori principali. Le fonti complete sono indicate nei paragrafi del capitolo 3; «elab.» indica un'elaborazione degli autori sui dati della fonte.

::: {.parte numero="1" titolo="Introduzione e quadro analitico"}
Obiettivo, quadro concettuale, statuto delle affermazioni.
:::

# 1.1 Obiettivo

Il rapporto documenta, con i dati disponibili per il 2026, le forme in cui il funzionamento dell'economia capitalistica in Italia si traduce in richieste rivolte a lavoratrici, lavoratori e famiglie: vendere tempo di lavoro, comprare, indebitarsi, pagare una rendita per abitare, svolgere gratuitamente il lavoro di cura, cedere dati e attenzione, accettare un certo quadro di norme. Lo scopo è descrittivo: raccogliere indicatori, eventi documentati e interventi normativi dell'anno, e ordinarli in un quadro analitico esplicito. Il rapporto non stima relazioni causali fra gli indicatori.

# 1.2 Il quadro analitico

Il quadro di riferimento è il circuito del capitale descritto da Marx: una somma di denaro (D) compra merci (M), fra cui la forza lavoro e i mezzi di produzione, e ritorna come somma di denaro accresciuta (D').^[K. Marx, *Il capitale. Critica dell'economia politica*, libro I (1867), sezioni II e III.] Perché il circuito si ripeta devono essere soddisfatte alcune condizioni, che nel quadro de *La rivoluzione silenziosa* sono formulate come dieci «richieste» rivolte a chi lavora. Ciascuna è trattata qui come una dimensione osservabile attraverso indicatori (tabella 2 e figura 1).

| Dimensione | Che cosa richiede | Indicatori usati nel rapporto |
|:-----------------|:------------------------------------------|:--------------------------------------------------|
| 1. Tempo | vendere tempo di lavoro: durata, intensità, disponibilità | retribuzioni contrattuali e prezzi; infortuni e malattie professionali; disoccupazione |
| 2. Proprietà | lavorare con mezzi di produzione posseduti da altri | distribuzione della ricchezza; quota di lavoro dipendente; decisioni produttive |
| 3. Consumi | comprare ciò che si produce, perché il valore si realizzi | prezzi; vendite in valore e in volume; pubblicità; acquisti rateali |
| 4. Credito | far lavorare i risparmi per altri e indebitarsi | tassi attivi e passivi; utili bancari; flussi finanziari delle famiglie; azzardo |
| 5. Abitazione | pagare una rendita per avere un'abitazione | affitti; residenti e usi turistici; politiche abitative |
| 6. Cura | garantire a basso costo la riproduzione della forza lavoro | occupazione femminile; servizi per l'infanzia; nascite; spesa sanitaria |
| 7. Dati | trasformare attenzione, dati e conoscenza comune in merce | pubblicità digitale; uso dei social; dati dei lavoratori; accesso alle piattaforme |
| 8. Desideri | interiorizzare come desideri le richieste del sistema | pubblicità per settore; sponsorizzazioni dell'azzardo; benessere psicologico |
| 9. Norme | un quadro normativo e istituzionale che renda normali le altre richieste | struttura del prelievo; legge di bilancio; norme su salario, filiere, protesta; partecipazione |
| 10. Filiere | catene produttive lunghe, con lavoro a basso costo spesso migrante | importazioni; paghe nei campi; misure nelle filiere della moda |

Table: Le dieci dimensioni del quadro analitico e gli indicatori usati.

```{=latex}
\begin{figure}[H]
\centering
\begin{tikzpicture}[x=1cm,y=1cm]
\def\R{4.6}
\foreach \i/\t in {1/tempo,2/proprietà,3/consumi,4/credito,5/abitazione,6/cura,7/dati,8/desideri,9/norme,10/filiere}{
  \pgfmathsetmacro\a{90-(\i-1)*36}
  \node[fill=menta, draw=verde, line width=0.6pt, rounded corners=1.2mm, minimum width=2.35cm, minimum height=0.9cm, align=center, font=\footnotesize, text=terrascura] (n\i) at (\a:\R) {{\lexbold\i}\\ \t};
}
\foreach \i in {1,...,10}{
  \pgfmathtruncatemacro\j{mod(\i,10)+1}
  \draw[-{Stealth[length=2.2mm]}, color=terra, line width=0.7pt, shorten >=2pt, shorten <=2pt] (n\i) to[bend left=14] (n\j);
}
\node[font=\anton\fontsize{24}{28}\selectfont, text=verde] at (0,1.05) {D \,–\, M \,–\, D'};
\node[align=center, font=\small, text=terrascura, text width=5.2cm] at (0,-0.65) {denaro che compra forza lavoro\\e mezzi di produzione per\\tornare denaro accresciuto};
\end{tikzpicture}
\caption{Quadro analitico: le dieci dimensioni come condizioni del circuito del capitale (denaro, merce, denaro accresciuto). È uno schema concettuale, non una rappresentazione di dati.}
\end{figure}
```

# 1.3 Statuto delle affermazioni

Nel rapporto si distinguono quattro tipi di affermazione.

- **Dato**: valore pubblicato da una fonte, riportato con il periodo di riferimento e la fonte in nota.
- **Elaborazione**: calcolo degli autori su dati pubblicati (quote, rapporti, costi mensili). È segnalato nel testo e descritto nell'Appendice C.
- **Evento documentato**: fatto riportato da fonti istituzionali o di stampa, come un provvedimento, una sentenza o una decisione, descritto nello stato in cui si trova a fine 2026.
- **Interpretazione**: lettura dei dati nel quadro analitico. Compare solo nei riquadri «Nota interpretativa», nella «Lettura d'insieme» della Sintesi e nel capitolo 4.

::: {.parte numero="2" titolo="Dati e metodo"}
Periodo di riferimento, fonti, elaborazioni, qualità dei dati.
:::

# 2.1 Periodo di riferimento

Tutti i valori analizzati si riferiscono al 2026. Poiché l'anno non è concluso e molti dati escono con mesi di ritardo, per ogni indicatore si usa il periodo più lungo già pubblicato: i primi dieci mesi, i primi nove, un semestre, un trimestre o un singolo mese. I valori di anni precedenti compaiono solo come termine di confronto, di norma lo stesso periodo del 2025. Le grandezze per cui non esiste alcun dato 2026, nemmeno parziale, non sono state sostituite con dati di anni precedenti: sono elencate nell'Appendice A con l'ultimo valore disponibile.

# 2.2 Fonti

Si sono usate le fonti primarie quando accessibili: Istat, Banca d'Italia, INAIL, ABI, Garante per la protezione dei dati personali, Autorità garante della concorrenza e del mercato, Commissione europea, Camera dei deputati, Senato, ministeri. Quando la fonte primaria non era accessibile si cita la stampa che ne riporta i dati, con testata e data. Le fonti sono indicate in nota; nelle tabelle compare una forma abbreviata.

# 2.3 Elaborazioni

Le elaborazioni sono semplici e verificabili: quote percentuali, rapporti fra tassi, scomposizioni di un totale, costi mensili calcolati da un prezzo al metro quadro. Ognuna è descritta nell'Appendice C.

# 2.4 Qualità dei dati e limiti

- **Infortuni.** I dati INAIL sono denunce, non casi riconosciuti, e per il 2026 sono provvisori. Escludono gli studenti; gli infortuni avvenuti nel tragitto fra casa e lavoro (in itinere) sono contati a parte.
- **Retribuzioni.** L'indice Istat delle retribuzioni contrattuali misura gli aumenti previsti dai contratti nazionali, non le retribuzioni effettive. Il confronto con i prezzi usa l'IPCA, come fa l'Istat.
- **Affitti.** I valori di idealista sono prezzi richiesti negli annunci, non canoni effettivi. Le serie trimestrali pubblicate nel corso del 2026 non sono del tutto coerenti fra loro: si usano solo i valori del terzo trimestre.
- **Azzardo.** La «raccolta» comprende le vincite, spesso rigiocate; la perdita netta dei giocatori («spesa») è la differenza fra raccolta e vincite.
- **Periodi parziali.** Un trimestre o un mese possono non rappresentare l'anno intero, per effetti stagionali o eventi isolati.
- **Eventi documentati.** I casi descritti non sono statisticamente rappresentativi: illustrano meccanismi, non ne misurano la diffusione.
- **Fonti discordanti.** Quando due fonti danno valori diversi per la stessa grandezza, lo si segnala nell'Appendice B.

# 2.5 Eventi giudiziari e amministrativi

Le vicende giudiziarie sono descritte nello stato in cui si trovano a fine 2026. Il controllo giudiziario e l'amministrazione giudiziaria sono misure di prevenzione e non condanne; una sentenza di primo grado non è definitiva; per la Costituzione nessuno è colpevole prima della condanna definitiva. Non si nominano persone private coinvolte nei procedimenti; le società sono nominate solo per provvedimenti di un'autorità pubblica o per fatti già pubblici, insieme al loro esito.

::: {.parte numero="3" titolo="Risultati"}
Le dieci dimensioni: indicatori, eventi documentati, interventi normativi.
:::

Ogni paragrafo di questo capitolo presenta gli indicatori della dimensione (tabelle e figure), gli eventi documentati più rilevanti del 2026, gli interventi normativi o istituzionali dell'anno e, in un riquadro separato, una breve nota interpretativa.

# 3.1 Tempo di lavoro, salari e salute

## Indicatori

| Indicatore | Valore | Periodo | Confronto | Fonte |
|:----------------------------------------------|:-------------|:--------------|:------------------------|:-----------|
| Retribuzioni contrattuali orarie, totale economia, variazione annua | +2,6% | I trim. (media) | IPCA +1,4% (elab.) | Istat |
| | +2,5% | II trim. (media) | IPCA +3,0% | Istat |
| | +2,5% | settembre | IPCA +4,2% | Istat |
| Retribuzioni contrattuali orarie, settore privato | +2,3% | settembre | circa 2 punti sotto l'IPCA | Istat |
| Dipendenti in attesa di rinnovo del contratto | 2,5 milioni | fine settembre | attesa media 20,8 mesi | Istat |
| Salari reali, variazione annua | +1,3% | I trim. | −6,1% rispetto al I trim. 2021 | OCSE |
| Denunce di infortunio in occasione di lavoro | 365.159 | gen.-ott. | +4,1% | INAIL |
| Denunce di infortunio mortale in occasione di lavoro | 673 | gen.-ott. | 652 nel 2025 (+3,2%) | INAIL |
| Denunce di infortunio mortale in itinere | | gen.-ott. | +11,8% | INAIL |
| Denunce di malattia professionale | 94.394 | gen.-ott. | 81.494 nel 2025 (+15,8%) | INAIL |
| Disoccupati, variazione annua | +264.000 (+18,3%) | III trim. | circa 1,7 milioni in totale | Istat |
| Tasso di disoccupazione | 6,5% | ottobre | 15-24 anni: 21,8% | Istat |

Table: Tempo di lavoro, salari e salute: indicatori 2026.

Dopo dieci trimestri in cui la crescita delle retribuzioni contrattuali aveva superato quella dei prezzi, nel secondo trimestre del 2026 il rapporto si inverte: +2,5% le retribuzioni, +3,0% l'IPCA.^[Istat, «Retribuzioni contrattuali, aprile-giugno 2026», 29 luglio 2026, in Sky TG24, 31 luglio 2026: <https://tg24.sky.it/economia/2026/07/31/lavoro-stipendi-inflazione-potere-acquisto>; per il primo trimestre, Istat, «Retribuzioni contrattuali, gennaio-marzo 2026», 29 aprile 2026: <https://www.istat.it/comunicato-stampa/retribuzioni-contrattuali-gennaio-marzo-2026/>.] Nel settore privato le retribuzioni crescono meno dell'inflazione già da aprile, e a settembre la distanza è di circa due punti percentuali; nella media dei primi nove mesi l'aumento è del 2,5%.^[Istat, «Retribuzioni contrattuali, luglio-settembre 2026», 30 ottobre 2026: <https://www.istat.it/comunicato-stampa/retribuzioni-contrattuali-luglio-settembre-2026/>.] La figura 2 mette a confronto l'andamento mensile dell'IPCA con i valori disponibili delle retribuzioni contrattuali. Nel primo trimestre i salari reali crescevano dell'1,3% su un anno, ma restavano del 6,1% sotto il livello del primo trimestre 2021.^[OCSE, *Prospettive dell'occupazione 2026*, scheda sull'Italia: <https://www.oecd.org/it/publications/prospettive-dell-occupazione-ocse-2026_7110bbbd-it/italia_5798d4c8-it>.]

```{=latex}
\begin{figure}[H]
\centering
\begin{tikzpicture}
\begin{axis}[rs, width=15.6cm, height=6.4cm, ymin=0, ymax=6.4, xmin=0.6, xmax=11.6,
  xtick={1,...,11}, xticklabels={gen,feb,mar,apr,mag,giu,lug,ago,set,ott,nov},
  xticklabel style={text height=1.6ex,text depth=0.3ex},
  ylabel={variazione \% su un anno}, ytick={0,1,...,6}, yticklabels={0,1,2,3,4,5,6}, ymajorgrids, grid style={black!10},
  legend pos=north west]
\addplot[ocra, line width=1.6pt, mark=*, mark size=1.6pt] coordinates {(1,1.0)(2,1.5)(3,1.6)(4,2.8)(5,3.2)(6,3.0)(7,2.9)(8,3.2)(9,4.2)(10,5.6)(11,5.6)};
\addlegendentry{prezzi al consumo, IPCA (mensile)}
\addplot[verde, only marks, mark=square*, mark size=2.6pt] coordinates {(3,2.4)(6,2.4)(9,2.5)};
\addlegendentry{retribuzioni contrattuali orarie (valori mensili pubblicati)}
\draw[verde, dashed, line width=0.9pt] (axis cs:1,2.5) -- (axis cs:9,2.5);
\node[anchor=north, font=\scriptsize, text=verde] at (axis cs:7.5,2.35) {retribuzioni, media gen.-set.: +2,5\%};
\node[anchor=north, font=\scriptsize, text=terrascura] at (axis cs:1,0.9) {1,0};
\node[anchor=south, font=\scriptsize, text=terrascura] at (axis cs:4,2.95) {2,8};
\node[anchor=south, font=\scriptsize, text=terrascura] at (axis cs:9,4.35) {4,2};
\node[anchor=south, font=\scriptsize, text=terrascura] at (axis cs:10,5.75) {5,6};
\node[anchor=south, font=\scriptsize, text=terrascura] at (axis cs:11,5.75) {5,6};
\end{axis}
\end{tikzpicture}
\caption{Prezzi e retribuzioni contrattuali nel 2026: variazione percentuale rispetto allo stesso mese del 2025. La linea indica l'IPCA mensile; i quadrati le variazioni delle retribuzioni contrattuali orarie pubblicate per marzo (2,4), giugno (2,4) e settembre (2,5); la linea tratteggiata la media gennaio-settembre. Fonti: Istat, prezzi al consumo (dati definitivi di novembre 2026) e retribuzioni contrattuali (comunicati trimestrali 2026).}
\end{figure}
```

Fra gennaio e ottobre l'INAIL ha ricevuto 673 denunce di infortunio mortale in occasione di lavoro, contro 652 nello stesso periodo del 2025, e 365.159 denunce di infortunio (+4,1%). Le denunce di malattia professionale sono 94.394, il 15,8% in più (figura 3).^[INAIL, dati di ottobre 2026, in Avvenire, 7 dicembre 2026: <https://www.avvenire.it/inail-in-10-mesi-in-aumentati-i-morti-sul-lavoro-673-denunce_116851>.] Nel tragitto fra casa e lavoro le denunce di infortunio crescono del 5,3% e quelle con esito mortale dell'11,8%.^[Il Sole 24 Ore Radiocor, 7 dicembre 2026: <https://en.ilsole24ore.com/radiocor/nRC_07.12.2026_17.01_411>.] Gli aumenti maggiori di infortuni si registrano nella sanità e assistenza sociale (+5,5%) e negli alloggi e ristorazione (+3,7%). Nei primi nove mesi le morti denunciate ogni 100.000 occupati passano da 2,36 a 2,42; nel solo mese di settembre le denunce di morte sono 91.^[Il Giorno, su dati INAIL di settembre 2026: <https://www.ilgiorno.it/ultimaora/inail-nei-primi-nove-mesi-4abaddda>.] Nel lungo periodo, invece, le denunce di infortunio in rapporto agli occupati diminuiscono: 1.502 ogni 100.000 nel 2026, contro 1.688 nel 2019.

```{=latex}
\begin{figure}[H]
\centering
\begin{tikzpicture}
\begin{axis}[rsbarre, width=11.5cm, height=6.2cm, xmin=0, xmax=19,
  ytick={1,...,5},
  yticklabels={Infortuni in occasione di lavoro,Infortuni in itinere,Infortuni mortali in occasione di lavoro,Infortuni mortali in itinere,Malattie professionali},
  rslab]
\addplot[fill=verde, draw=none] coordinates {(4.1,1) [+4,1\,\%] (5.3,2) [+5,3\,\%] (3.2,3) [+3,2\,\%] (11.8,4) [+11,8\,\%] (15.8,5) [+15,8\,\%]};
\end{axis}
\end{tikzpicture}
\caption{Denunce di infortunio e di malattia professionale: variazione percentuale fra gennaio e ottobre 2026 rispetto allo stesso periodo del 2025 (dati provvisori, studenti esclusi). Fonte: INAIL, dati di ottobre 2026.}
\end{figure}
```

A ottobre gli occupati sono 24 milioni 314mila, 152.000 più di un anno prima.^[Istat, «Occupati e disoccupati, ottobre 2026», 2 dicembre 2026: <https://www.istat.it/comunicato-stampa/occupati-e-disoccupati-dati-provvisori-ottobre-2026/>.] Nel terzo trimestre, tuttavia, i disoccupati sono 264.000 più di un anno prima (+18,3%), anche perché è diminuito il numero di persone inattive che non cercano lavoro.^[Istat, «Il mercato del lavoro. III trimestre 2026», 11 dicembre 2026: <https://www.istat.it/comunicato-stampa/il-mercato-del-lavoro-iii-trimestre-2026/>; Orizzonte Scuola, 13 dicembre 2026.] A ottobre il tasso di disoccupazione è del 6,5%, quello dei giovani fra 15 e 24 anni del 21,8%.^[ItaliaOggi, 2 dicembre 2026: <https://www.italiaoggi.it/economia-e-politica/lavoro-a-ottobre-piu-occupati-ma-la-disoccupazione-sale-al-6-5-giovani-al-21-8-e3pv2dh9>.] Sul tempo fuori orario, un'indagine Eudaimon-Censis del 2026 rileva che il 45,8% dei lavoratori intervistati prova ansia o disagio per le comunicazioni di lavoro ricevute fuori dall'orario.^[Eudaimon e Censis, nono Rapporto sul welfare aziendale, 2026.]

## Eventi documentati: le piattaforme di consegna

Il 9 febbraio 2026 la procura di Milano dispone in via d'urgenza il controllo giudiziario di Foodinho, la società italiana del gruppo Glovo, in un'indagine per intermediazione illecita e sfruttamento del lavoro (articolo 603-bis del codice penale); il 19 febbraio il giudice per le indagini preliminari convalida la misura. I rider interessati sono circa 40.000. Secondo gli accertamenti, in alcuni casi i compensi erano fino al 76,95% sotto la soglia di povertà e fino all'81,62% sotto i minimi dei contratti collettivi.^[Il Giorno e L'Espresso, 9 febbraio 2026; AGI, 25 febbraio 2026.] In un parere del 18 agosto la procura stima che nel solo giugno 2026 oltre 26.000 rider abbiano lavorato più di 342.000 ore non retribuite, circa il 30% dell'attività, corrispondente al tempo di attesa fra una consegna e l'altra, e che i contributi non versati fra il 2022 e il 2024 superino i 38 milioni di euro.^[Il Giorno, 26 agosto 2026: <https://www.ilgiorno.it/milano/cronaca/rider-compensi-r9nmaogi>.] Una misura analoga è disposta il 25 febbraio per Deliveroo Italy, che ha circa 20.000 rider.^[AGI e Il Giorno, 25 febbraio 2026.]

::: {.limite titolo="Stato della vicenda a fine 2026"}
Il 21 settembre il giudice ha respinto la richiesta della procura di imporre l'assunzione di tutti i rider: la qualificazione del rapporto spetta, caso per caso, al giudice del lavoro. Il controllo giudiziario è rimasto in vigore e Glovo ha presentato un piano con un minimo di 3 euro a consegna e 14 euro lordi l'ora.^[Il Giorno, 21 settembre 2026: <https://www.ilgiorno.it/milano/cronaca/rider-glovo-u72m7367>.] Si tratta di misure di prevenzione all'interno di indagini aperte, non di condanne.
:::

## Interventi normativi

Dal 2 dicembre 2026 è in vigore il decreto legislativo 208 del 2026, che recepisce la direttiva europea sul lavoro tramite piattaforme digitali. Quando una piattaforma esercita poteri di direzione e controllo, anche attraverso sistemi automatizzati, il rapporto si presume di lavoro subordinato, salvo prova contraria; per i contratti già in corso la presunzione vale dal 2 dicembre. Il decreto prevede obblighi di trasparenza sugli algoritmi e la nullità dei licenziamenti decisi da sistemi automatizzati.^[Ministero del Lavoro, «Lavoro su piattaforme, recepita la Direttiva UE»: <https://lavoro.gov.it/notizie/pagine/lavoro-su-piattaforme-recepita-la-direttiva-ue>; PMI.it, scheda sul decreto 208/2026: <https://www.pmi.it/economia/lavoro/475800/piattaforme-digitali-lavoratori-da-assumere-in-arrivo-la-legge.html>.] Per i rider la presunzione era già stata introdotta dal decreto-legge 62 del 2026.

::: {.da titolo="Nota interpretativa"}
Nel quadro analitico, questa dimensione riguarda il tempo di vita venduto e il suo prezzo. Il 2026 mostra una riduzione del potere d'acquisto orario: con aumenti contrattuali stabili intorno al 2,5% e prezzi in accelerazione, a parità di salario la stessa quantità di beni richiede più ore di lavoro. Le ore di attesa non retribuite documentate nel caso delle piattaforme sono, nella terminologia di Marx, la forma più evidente di pluslavoro: tempo a disposizione dell'impresa e non pagato. L'aumento delle malattie professionali denunciate indica, con le cautele dette sui dati, che il costo del lavoro si manifesta anche sulla salute.
:::

# 3.2 Proprietà dei mezzi di produzione

## Indicatori

| Indicatore | Valore | Periodo | Fonte |
|:-------------------------------------------------------|:--------------------------------------|:------------|:-----------|
| Quota della ricchezza netta: 10% più ricco / 40% centrale / 50% meno ricco | 60,4% / 32,3% (elab.) / 7,3% | I trim. | Banca d'Italia |
| Ricchezza netta per famiglia: media / mediana | 450.767 € / meno di 178.000 € | I trim. | Banca d'Italia |
| Occupati / dipendenti / autonomi | 24,314 / 19,048 / 5,265 milioni | ottobre | Istat |
| Dipendenti sul totale degli occupati | 78,3% (elab.) | ottobre | Istat |
| Produzione Stellantis in Italia | 340.745 veicoli (+28,3%; −12% sul 2024) | gen.-set. | FIM-CISL |
| Stima della produzione Stellantis per l'intero 2026 | circa 450.000 veicoli (prima 500.000) | ottobre | FIM-CISL |
| Stabilimento di Cassino | 8.897 auto (−37,1%); 56 giornate lavorate | gen.-set. | FIM-CISL |
| Stabilimento di Melfi | 47.580 veicoli (+77,2%); oltre 201.000 nel 2019 | gen.-set. | FIM-CISL |

Table: Proprietà dei mezzi di produzione: indicatori 2026.

Nel primo trimestre del 2026 il 10% più ricco delle famiglie detiene il 60,4% della ricchezza netta, la metà meno ricca il 7,3% (figura 4). La ricchezza media per famiglia è di 450.767 euro, ma la metà delle famiglie ne possiede meno di 178.000: la media è sostenuta dai patrimoni più elevati.^[Banca d'Italia, conti distributivi sulla ricchezza delle famiglie, primo trimestre 2026, in QuiFinanza: <https://quifinanza.it/economia/finanza/ricchezza-italia-media-451mila-mediana-178mila/1012971/>.] A ottobre, su 24 milioni 314mila occupati, 19 milioni 48mila sono dipendenti (16 milioni 586mila a tempo indeterminato e 2 milioni 462mila a termine) e 5 milioni 265mila autonomi: i dipendenti sono il 78,3% del totale.

```{=latex}
\begin{figure}[H]
\centering
\begin{tikzpicture}[x=1cm,y=1cm]
\definecolor{qa}{HTML}{7DB97F}\definecolor{qb}{HTML}{23743C}\definecolor{qc}{HTML}{13401F}
\node[anchor=south west, inner sep=0pt, font=\lexbold\small, text=terrascura] at (0,3.25) {Le famiglie, divise in tre gruppi per ricchezza};
\fill[qa, rounded corners=0.9mm] (0,2.45) rectangle (8.04,3.1);
\fill[qb, rounded corners=0.9mm] (8.10,2.45) rectangle (14.53,3.1);
\fill[qc, rounded corners=0.9mm] (14.59,2.45) rectangle (16.2,3.1);
\node[anchor=west, font=\lexmedium\footnotesize, text=terrascura] at (0.12,2.775) {50\%};
\node[anchor=west, font=\lexmedium\footnotesize, text=white] at (8.22,2.775) {40\%};
\node[anchor=west, font=\lexmedium\footnotesize, text=white] at (14.71,2.775) {10\%};
\node[anchor=south west, inner sep=0pt, font=\lexbold\small, text=terrascura] at (0,1.95) {Quota della ricchezza netta totale posseduta da ciascun gruppo};
\fill[qa, rounded corners=0.9mm] (0,1.15) rectangle (1.17,1.8);
\fill[qb, rounded corners=0.9mm] (1.23,1.15) rectangle (6.43,1.8);
\fill[qc, rounded corners=0.9mm] (6.49,1.15) rectangle (16.2,1.8);
\node[anchor=west, font=\lexmedium\footnotesize, text=terrascura] at (0.06,1.475) {7,3\%};
\node[anchor=west, font=\lexmedium\footnotesize, text=white] at (1.35,1.475) {32,3\%};
\node[anchor=west, font=\lexmedium\footnotesize, text=white] at (6.61,1.475) {60,4\%};
\fill[qa, rounded corners=0.5mm] (0,0.3) rectangle (0.32,0.62);
\node[anchor=west, font=\footnotesize, text=terrascura] at (0.42,0.46) {50\% meno ricco};
\fill[qb, rounded corners=0.5mm] (4.6,0.3) rectangle (4.92,0.62);
\node[anchor=west, font=\footnotesize, text=terrascura] at (5.02,0.46) {40\% centrale};
\fill[qc, rounded corners=0.5mm] (8.6,0.3) rectangle (8.92,0.62);
\node[anchor=west, font=\footnotesize, text=terrascura] at (9.02,0.46) {10\% più ricco};
\end{tikzpicture}
\caption{Distribuzione della ricchezza netta delle famiglie, primo trimestre 2026. Sopra, le famiglie divise in tre gruppi; sotto, la quota della ricchezza netta totale di ciascun gruppo (la quota del 40\% centrale è un'elaborazione: 100 meno 60,4 meno 7,3). Fonte: Banca d'Italia, conti distributivi sulla ricchezza delle famiglie.}
\end{figure}
```

Nei primi nove mesi gli stabilimenti italiani di Stellantis producono 340.745 veicoli, il 28,3% in più dello stesso periodo del 2025 ma ancora il 12% in meno del 2024; la stima per l'intero anno scende da 500.000 a circa 450.000 veicoli. L'andamento è molto diverso fra stabilimenti: a Melfi si producono 47.580 veicoli (+77,2%), contro oltre 201.000 nello stesso periodo del 2019; a Cassino 8.897 automobili (−37,1%), e i circa 2.120 addetti lavorano 56 giornate in nove mesi, cinque o sei al mese.^[FIM-CISL, rapporto sulla produzione Stellantis in Italia nei primi nove mesi del 2026, in Teleborsa, 6 ottobre 2026: <https://www.teleborsa.it/DettaglioNews/105_2026-10-06_TLB/Stellantis-Fim-Cisl-in-Italia-produzione-a-340745-veicoli-nei-nove-mesi-283.html>; MotorBox e AGI, 6 ottobre 2026.]

## Eventi documentati: la cooperativa nata dalla GKN

Nel luglio 2021 la GKN Driveline di Campi Bisenzio, allora di proprietà di un fondo britannico, aprì il licenziamento collettivo di tutti i 422 dipendenti; ne è seguito un presidio permanente davanti allo stabilimento, arrivato a 1.829 giorni nel luglio 2026. Una parte dei lavoratori ha costituito la cooperativa GFF e l'ha finanziata con un azionariato popolare: oltre 1,15 milioni di euro da circa 2.000 sottoscrittori. Il 12 luglio 2026 un'assemblea dei soci con più di 500 partecipanti approva l'avvio dell'attività a partire dalle cargo bike. Il piano prevede la partenza a settembre in un capannone in affitto, circa 25 posti di lavoro nel primo anno e 47 al quinto, e in seguito l'installazione e il riciclo di pannelli fotovoltaici. Per lo stabilimento di Campi non risultano progetti industriali concreti.^[L'Indipendente, 16 luglio 2026: <https://www.lindipendente.online/2026/07/16/ex-gkn-dopo-5-anni-di-lotta-i-lavoratori-lanciano-la-reindustrializzazione-autogestita/>; Pressenza, luglio 2026: <https://www.pressenza.com/it/2026/07/ex-gkn-la-cooperativa-gff-pronta-a-salpare/>; Altreconomia, 13 luglio 2026.]

::: {.limite titolo="Stato della vicenda a fine 2026"}
Nelle fonti consultate non risulta un resoconto pubblico dell'avvio effettivo della produzione previsto per settembre: il dato va verificato.
:::

## Interventi normativi

La legge 76 del 2025, nata da una proposta di iniziativa popolare, disciplina la partecipazione dei lavoratori alla gestione, agli utili e al capitale delle imprese, lasciandola alla scelta delle imprese e della contrattazione. Per le imprese in crisi rilevate dai lavoratori in forma cooperativa (*workers buyout*), una memoria depositata alla Commissione Lavoro della Camera nel maggio 2026 conta 99 imprese «rigenerate» fra il 2011 e il 2025.^[Memoria depositata alla Commissione Lavoro della Camera, maggio 2026: <https://documenti.camera.it/leg19/documentiAcquisiti/COM11/Audizioni/leg19.com11.Audizioni.Memoria.PUBBLICO.ideGes.89868.13-05-2026-11-43-06.333.pdf>.]

::: {.da titolo="Nota interpretativa"}
Nel quadro analitico, la seconda dimensione riguarda la separazione fra chi lavora e i mezzi di produzione: quasi quattro occupati su cinque lavorano con mezzi che non possiedono. La ricchezza complessiva comprende l'abitazione, distribuita in modo diseguale ma diffuso; la proprietà delle imprese è molto più concentrata (Appendice A). Il caso di Cassino mostra come il volume di lavoro di un territorio dipenda da decisioni prese dalla proprietà secondo criteri di redditività di gruppo; la cooperativa GFF rappresenta il tentativo opposto, cioè la proprietà collettiva dei mezzi, con i rischi di ogni impresa.
:::

# 3.3 Consumi e realizzazione del valore

## Indicatori

| Indicatore | Valore | Periodo | Fonte |
|:-------------------------------------------------------|:--------------------------------------|:------------|:-----------|
| Inflazione, indice NIC / IPCA, variazione annua | +5,4% / +5,6% | novembre | Istat |
| Inflazione media acquisita per il 2026: indice generale / componente di fondo | +3,3% / +1,8% | novembre | Istat |
| Vendite al dettaglio, valore / volume, variazione annua | +0,9% / −1,6% | ottobre | Istat |
| Vendite di prodotti alimentari, valore / volume | +1,7% / −1,2% | ottobre | Istat |
| Vendite al dettaglio, valore / volume | +1,9% / +0,4% | gen.-set. | Istat |
| Spesa stimata nella settimana del Black Friday | 6,6 mld € (262 € a persona; +3,1%) | novembre | Confcommercio |
| Investimenti pubblicitari, variazione | +0,4% | gen.-ott. | Nielsen |
| «Compra ora, paga dopo», crescita | +30,1% (73% dei contratti sotto i 1.000 €) | I sem. | CRIF |

Table: Consumi: indicatori 2026.

A novembre l'indice NIC cresce del 5,4% su un anno (5,5% a ottobre); l'IPCA del 5,6%. L'aumento è trainato dai beni (+7,7%) e in particolare dagli energetici, regolamentati (+62,8%) e non regolamentati (+30,6%); i servizi crescono del 2,5%, i prodotti alimentari del 2,5%, il «carrello della spesa» (alimentari e prodotti per la casa e la persona) del 2,2%, l'inflazione di fondo dell'1,7% (figura 5). L'inflazione media già acquisita per il 2026 è del 3,3%.^[Istat, «Prezzi al consumo, novembre 2026», dati definitivi, 16 dicembre 2026: <https://www.istat.it/comunicato-stampa/prezzi-al-consumo-novembre-2026/>.]

```{=latex}
\begin{figure}[H]
\centering
\begin{tikzpicture}
\begin{axis}[rsbarre, width=11.5cm, height=6.6cm, xmin=0, xmax=72,
  ytick={1,...,8},
  yticklabels={Indice generale,Beni,Servizi,Energetici regolamentati,Energetici non regolamentati,Prodotti alimentari,Carrello della spesa,Inflazione di fondo},
  rslab]
\addplot[fill=verde, draw=none] coordinates {(5.4,1) [+5,4\,\%] (7.7,2) [+7,7\,\%] (2.5,3) [+2,5\,\%] (62.8,4) [+62,8\,\%] (30.6,5) [+30,6\,\%] (2.5,6) [+2,5\,\%] (2.2,7) [+2,2\,\%] (1.7,8) [+1,7\,\%]};
\end{axis}
\end{tikzpicture}
\caption{Prezzi al consumo per componente, novembre 2026: variazione percentuale rispetto a novembre 2025 (indice NIC). Fonte: Istat, prezzi al consumo, dati definitivi di novembre 2026.}
\end{figure}
```

Le vendite al dettaglio crescono in valore e diminuiscono in quantità: a ottobre +0,9% in valore e −1,6% in volume rispetto a un anno prima; per i prodotti alimentari +1,7% in valore e −1,2% in volume. Nei primi nove mesi la crescita è dell'1,9% in valore e dello 0,4% in volume; le vendite online, a ottobre, crescono del 4,1% in valore (figura 6).^[Istat, «Commercio al dettaglio, ottobre 2026», 4 dicembre 2026: <https://www.istat.it/comunicato-stampa/commercio-al-dettaglio-ottobre-2026/>.]

```{=latex}
\begin{figure}[H]
\centering
\begin{tikzpicture}
\begin{axis}[rs, ybar, width=13cm, height=6.2cm, bar width=20pt, ymin=-2.6, ymax=2.8,
  symbolic x coords={tot,ali,nove}, xtick=data,
  xticklabels={{Totale, ottobre},{Alimentari, ottobre},{Totale, gennaio-settembre}},
  xticklabel style={text height=1.6ex,text depth=0.3ex},
  axis x line=bottom, x axis line style={draw=none}, xtick style={draw=none},
  ylabel={variazione \% su un anno}, ytick={-2,-1,0,1,2}, yticklabels={−2,−1,0,1,2}, ymajorgrids, grid style={black!10},
  enlarge x limits=0.25,
  legend style={at={(0.5,1.03)},anchor=south,legend columns=2,/tikz/every even column/.append style={column sep=0.6cm}},
  rslab,
  extra y ticks={0}, extra y tick labels={}, extra y tick style={grid=major, major grid style={black!45}}]
\addplot[fill=ocra, draw=none, area legend, bar shift=-11pt] coordinates {(tot,0.9) [+0,9] (ali,1.7) [+1,7] (nove,1.9) [+1,9]};
\addlegendentry{valore}
\addplot[fill=verde, draw=none, area legend, bar shift=11pt, nodes near coords align={below}] coordinates {(tot,-1.6) [−1,6] (ali,-1.2) [−1,2]};
\addlegendentry{volume}
\addplot[fill=verde, draw=none, bar shift=11pt, forget plot] coordinates {(nove,0.4) [+0,4]};
\end{axis}
\end{tikzpicture}
\caption{Vendite al dettaglio in valore e in volume, variazione percentuale rispetto allo stesso periodo del 2025. Fonte: Istat, commercio al dettaglio, ottobre 2026.}
\end{figure}
```

Secondo le stime di Confcommercio diffuse il 26 novembre, nella settimana del Black Friday la spesa è di 6,6 miliardi di euro, 262 euro a persona, di cui 4,3 miliardi online e 2,3 nei negozi: il 3,1% più del 2025 e il 131% più del 2018; sette consumatori su dieci dichiarano di usare le offerte per i regali di Natale.^[Confcommercio, Ufficio studi, «Black Friday 2026»: <https://www.confcommercio.it/ufficio-studi/black-friday-2026>; ANSA in Soldionline, 26 novembre 2026.] Nei primi dieci mesi gli investimenti pubblicitari crescono complessivamente dello 0,4%.^[Nielsen, dati gennaio-ottobre 2026, in Teleborsa, 15 dicembre 2026: <https://www.teleborsa.it/News/2026/12/15/pubblicita-in-calo-a-ottobre-ma-resta-resiliente-sui-dieci-mesi-47.html>.] Il pagamento rateale senza interessi offerto al momento dell'acquisto («compra ora, paga dopo») cresce nel primo semestre del 30,1%, e il 73% dei contratti riguarda importi inferiori a 1.000 euro.^[CRIF, in Teleborsa, 11 novembre 2026.]

## Interventi normativi

Dal 22 ottobre 2026 il decreto legislativo 176 del 2026 obbliga i produttori di alcuni beni, come lavatrici, frigoriferi e smartphone, a ripararli su richiesta anche dopo la scadenza della garanzia legale, gratuitamente o a un prezzo ragionevole; le violazioni sono sanzionate dall'Antitrust con importi da 5.000 a 50.000 euro, raddoppiati nei casi più gravi. Se durante la garanzia si sceglie la riparazione invece della sostituzione, la garanzia si estende di dodici mesi.^[PMI.it, «Diritto alla riparazione»: <https://www.pmi.it/economia/green-economy/407310/diritto-alla-riparazione.html>; decreto legislativo 25 settembre 2026, n. 176, Gazzetta Ufficiale n. 233 del 7 ottobre 2026; Edotto, 8 ottobre 2026: <https://edotto.com/articolo/diritto-alla-riparazione-nuovi-obblighi-per-le-imprese-garanzia-estesa-di-12-mesi>.]

::: {.da titolo="Nota interpretativa"}
Nel quadro analitico, il valore prodotto si realizza solo quando le merci sono vendute: la terza dimensione riguarda quindi la pressione a comprare. Nel 2026 la spesa delle famiglie cresce in valore e diminuisce in volume, cioè si paga di più per acquistare di meno; nello stesso anno crescono il credito rateale per gli acquisti e la pubblicità del settore finanziario (paragrafo 3.8). Il diritto alla riparazione, allungando la vita dei beni, agisce in direzione opposta alla rotazione accelerata delle merci.
:::

# 3.4 Risparmio, credito e azzardo

## Indicatori

| Indicatore | Valore | Periodo | Fonte |
|:-------------------------------------------------------|:--------------------------------------|:------------|:-----------|
| Tasso medio: conti correnti / tutti i depositi | 0,40% / 0,76% | ottobre | ABI |
| Tasso medio: tutti i prestiti / nuovi mutui per la casa | 4,28% / 3,67% | ottobre | ABI |
| TAEG dei nuovi prestiti al consumo | 10,8% | ottobre | Banca d'Italia |
| Rapporto fra TAEG del credito al consumo e tasso dei conti correnti | circa 27 (elab.) | ottobre | |
| Depositi delle famiglie in conto corrente | 1.163 mld € | maggio | Banca d'Italia |
| Acquisti netti di attività finanziarie delle famiglie (di cui risparmio gestito) | 23,9 mld € (15,4) | II trim. | Banca d'Italia |
| Aumento delle passività delle famiglie | 17,1 mld € | II trim. | Banca d'Italia |
| Credito al consumo: nuove erogazioni / cessione del quinto | +4,8% / +8,1% | gen.-set. | Assofin, CRIF, Prometeia |
| Utili netti delle cinque maggiori banche | oltre 22,5 mld € | gen.-set. | First Cisl |
| Gioco d'azzardo: raccolta / perdita netta dei giocatori | 45,4 / 5,7 mld € (+17% / +25%) | I trim. | ADM |
| Gioco d'azzardo: raccolta / perdita netta dei giocatori | 127,8 / 15,6 mld € | gen.-set. | MEF |

Table: Risparmio, credito e azzardo: indicatori 2026.

A ottobre il tasso medio sui conti correnti è dello 0,40%, quello su tutti i depositi dello 0,76%; il tasso medio su tutti i prestiti è del 4,28%, quello sui nuovi mutui per l'acquisto della casa del 3,67%. In un anno i prestiti crescono del 3,8% e i depositi del 2,9%.^[ABI, rapporto mensile di novembre 2026 (dati di ottobre), in Affaritaliani, 21 novembre 2026: <https://www.affaritaliani.it/economia/banche-prestiti-in-crescita-del-38-accelerano-anche-depositi-e-raccolta.html>.] Nello stesso mese il TAEG medio delle nuove erogazioni di credito al consumo è del 10,8%, come a settembre (era del 10,38% a luglio): circa ventisette volte il rendimento medio dei conti correnti indicato dall'ABI (figura 7).^[Banca d'Italia, «Banche e moneta: serie nazionali», 10 dicembre 2026, in Format Research: <https://formatresearch.com/2026/12/10/banche-e-moneta-serie-nazionali-banca-ditalia/>; per luglio, fascicolo del 9 ottobre 2026: <https://www.bancaditalia.it/pubblicazioni/moneta-banche/2026-moneta/statistiche_BAM_20261009.pdf>.] Per i soli conti correnti delle famiglie la Banca d'Italia indica ad agosto un rendimento medio dello 0,20%: rispetto a questo valore il TAEG del credito al consumo dello stesso mese (10,78%) è circa 54 volte più alto (elaborazione; Appendice B).^[Banca d'Italia, «Banche e moneta: serie nazionali», 9 ottobre 2026, in Affaritaliani, 9 ottobre 2026: <https://www.affaritaliani.it/economia/banche-mutui-vicini-al-4-e-credito-al-consumo-alle-stelle-i-conti-delle-famiglie-rendono-appena-lo-020.html>.]

```{=latex}
\begin{figure}[H]
\centering
\begin{tikzpicture}[x=1cm,y=1cm]
\def\s{0.72}
\draw[line width=0.4pt, color=black!20] (0,0.95) -- (0,5.65);
\node[anchor=west, font=\lexbold\scriptsize, text=terra] at (-6.55,6.0) {RENDIMENTO DEL RISPARMIO};
\node[anchor=east, align=right, text width=6.3cm, font=\footnotesize, text=terrascura] at (-0.2,5.25) {Conti correnti\\{\color{grigio}tasso medio, ottobre 2026}};
\fill[verde, rounded corners=0.8mm] (0,5.04) rectangle ({0.40*\s},5.46);
\fill[verde] (0,5.04) rectangle ({0.5*0.40*\s},5.46);
\node[anchor=west, font=\lexmedium\footnotesize, text=terrascura] at ({0.40*\s+0.05},5.25) {0,40\%};
\node[anchor=east, align=right, text width=6.3cm, font=\footnotesize, text=terrascura] at (-0.2,4.05) {Tutti i depositi\\{\color{grigio}tasso medio, ottobre 2026}};
\fill[verde, rounded corners=0.8mm] (0,3.84) rectangle ({0.76*\s},4.26);
\fill[verde] (0,3.84) rectangle (0.12,4.26);
\node[anchor=west, font=\lexmedium\footnotesize, text=terrascura] at ({0.76*\s+0.05},4.05) {0,76\%};
\node[anchor=west, font=\lexbold\scriptsize, text=terra] at (-6.55,3.15) {COSTO DEL CREDITO};
\node[anchor=east, align=right, text width=6.3cm, font=\footnotesize, text=terrascura] at (-0.2,2.4) {Tutti i prestiti\\{\color{grigio}tasso medio, ottobre 2026}};
\fill[verde, rounded corners=0.8mm] (0,2.19) rectangle ({4.28*\s},2.61);
\fill[verde] (0,2.19) rectangle (0.12,2.61);
\node[anchor=west, font=\lexmedium\footnotesize, text=terrascura] at ({4.28*\s+0.05},2.4) {4,28\%};
\node[anchor=east, align=right, text width=6.3cm, font=\footnotesize, text=terrascura] at (-0.2,1.2) {Credito al consumo\\{\color{grigio}TAEG delle nuove erogazioni, ottobre 2026}};
\fill[verde, rounded corners=0.8mm] (0,0.99) rectangle ({10.8*\s},1.41);
\fill[verde] (0,0.99) rectangle (0.12,1.41);
\node[anchor=west, font=\lexmedium\footnotesize, text=terrascura] at ({10.8*\s+0.05},1.2) {10,8\%};
\end{tikzpicture}
\caption{Tassi d'interesse bancari nel 2026 (percentuali annue). In alto il rendimento dei depositi, in basso il costo dei prestiti. Tutti i valori sono riferiti a ottobre. Fonti: ABI, rapporto mensile di novembre 2026; Banca d'Italia, «Banche e moneta: serie nazionali», 10 dicembre 2026.}
\end{figure}
```

Alla fine di maggio le famiglie tengono sui conti correnti 1.163 miliardi di euro.^[Adusbef su dati Banca d'Italia, in AGI, 23 agosto 2026: <https://www.agi.it/economia/news/2026-08-23/gestione-conto-corrente-38646594/>.] Nel secondo trimestre acquistano attività finanziarie per 23,9 miliardi, soprattutto strumenti del risparmio gestito (15,4 miliardi) e azioni, mentre le loro passività aumentano di 17,1 miliardi.^[Banca d'Italia, Conti finanziari, 15 ottobre 2026: <https://www.bancaditalia.it/pubblicazioni/conti-finanziari/2026-conti-finanziari/statistiche_CFI_20261015.pdf>.] Nei primi nove mesi le nuove erogazioni di credito al consumo crescono del 4,8%, a circa 56,4 miliardi, e la cessione del quinto dello stipendio o della pensione dell'8,1%, la forma più dinamica (+7,5% nel primo trimestre);^[Assofin, CRIF e Prometeia, Osservatorio sul credito al dettaglio n. 61, dicembre 2026, in Teleborsa, 21 dicembre 2026: <https://www.borsaitaliana.it/borsa/notizie/teleborsa/economia/credito-alle-famiglie-crescita-e-stabilita-nel-2026-179_2026-12-21_TLB.html>; MF Milano Finanza, 21 dicembre 2026; per il primo trimestre, Osservatorio n. 60, 25 giugno 2026.] nel primo semestre le richieste di prestiti personali aumentano del 5,6%.^[CRIF, Barometro del credito alle famiglie, in Teleborsa, 27 luglio 2026: <https://www.teleborsa.it/News/2026/07/27/crif-domanda-di-credito-al-consumo-in-crescita-nel-primo-semestre-103.html>.]

Nei primi nove mesi le cinque maggiori banche (Intesa Sanpaolo, UniCredit, Banco BPM, Monte dei Paschi, BPER) registrano utili netti per oltre 22,5 miliardi di euro.^[Elaborazione First Cisl, in Soldionline (ANSA), 10 novembre 2026: <https://www.soldionline.it/notizie/economia-politica/utili-big-bank-a-225-miliardi-in-9-mesi-perche-per-first-cisl-il-record-non-rica>.] Intesa Sanpaolo chiude i nove mesi con 8,2 miliardi di utile e nello stesso periodo distribuisce agli azionisti 7,8 miliardi, 6,1 dei quali in dividendi.^[Resoconto dei primi nove mesi 2026 della banca, in FinanzaOnline, novembre 2026.]

Nel primo trimestre il gioco d'azzardo raccoglie 45,44 miliardi di euro, il 17% in più dello stesso periodo del 2025. Le vincite sono 39,73 miliardi; la perdita netta dei giocatori è di 5,71 miliardi (+25%), di cui 2,68 entrano nelle casse dello Stato (figura 8).^[Agenzia delle dogane e dei monopoli, dati del primo trimestre 2026, in Avvenire, 24 luglio 2026: <https://www.avvenire.it/attualita/lazzardo-senza-freni-puntati-45-miliardi-in-tre-mesi_111295>.] Nei primi nove mesi la raccolta arriva a 127,8 miliardi e la perdita dei giocatori a 15,6 miliardi.^[Dati del Ministero dell'Economia illustrati alla Camera in risposta a un'interrogazione, in ItaliaOggi, 5 novembre 2026: <https://www.italiaoggi.it/diritto-e-fisco/fisco/giochi-la-raccolta-sale-a-127-8-mld-24-lonline-paga-meno-tasse-delle-slot-cnpaff7g>.]

```{=latex}
\begin{figure}[H]
\centering
\begin{tikzpicture}[x=1cm,y=1cm]
\def\k{0.355}
\node[anchor=south west, inner sep=0pt, font=\lexbold\small, text=terrascura] at (0,3.6) {Raccolta del primo trimestre: 45,44 miliardi di euro};
\fill[neutro, rounded corners=0.9mm] (0,2.85) rectangle ({39.73*\k},3.45);
\fill[ocra, rounded corners=0.9mm] ({39.73*\k+0.05},2.85) rectangle ({45.44*\k},3.45);
\node[anchor=west, font=\lexmedium\footnotesize, text=terrascura] at (0.12,3.15) {vincite 39,73};
\node[anchor=south east, font=\lexmedium\footnotesize, text=terrascura] at ({45.44*\k},3.47) {perdita netta 5,71};
\draw[black!40, dashed] ({39.73*\k+0.05},2.85) -- (0,1.9);
\draw[black!40, dashed] ({45.44*\k},2.85) -- (16.13,1.9);
\node[anchor=south west, inner sep=0pt, font=\lexbold\small, text=terrascura] at (0,1.15) {Perdita netta dei giocatori: 5,71 miliardi (scala ingrandita)};
\fill[verde, rounded corners=0.9mm] (0,0.4) rectangle ({2.68/5.71*16.13},1.0);
\fill[ocra, rounded corners=0.9mm] ({2.68/5.71*16.13+0.05},0.4) rectangle (16.13,1.0);
\node[anchor=west, font=\lexmedium\footnotesize, text=white] at (0.12,0.7) {allo Stato: 2,68};
\node[anchor=west, font=\lexmedium\footnotesize, text=terrascura] at ({2.68/5.71*16.13+0.17},0.7) {alla filiera del gioco: 3,03 (elab.)};
\end{tikzpicture}
\caption{Gioco d'azzardo, primo trimestre 2026 (miliardi di euro). Sopra, la raccolta divisa fra vincite e perdita netta dei giocatori; sotto, a scala ingrandita, la perdita netta divisa fra entrate dello Stato e quota restante alla filiera (elaborazione: 5,71 meno 2,68). Fonte: Agenzia delle dogane e dei monopoli, dati del primo trimestre 2026.}
\end{figure}
```

## Interventi normativi

Dal 20 novembre 2026 si applicano le nuove regole europee sul credito ai consumatori (decreto legislativo 212 del 2025): anche gran parte delle formule «compra ora, paga dopo» rientra fra i prestiti al consumo, con le relative verifiche e informazioni. Dal 2018 è vietata la pubblicità del gioco con vincite in denaro, sponsorizzazioni comprese (paragrafo 3.8). Per le persone con problemi di gioco è attivo il Telefono verde nazionale dell'Istituto superiore di sanità, 800 558822, gratuito e anonimo.^[Istituto superiore di sanità, Telefono verde nazionale per le problematiche legate al gioco d'azzardo: <https://www.iss.it/dipendenze/-/asset_publisher/zwfXwoiZC6zu/content/telefono-verde-nazionale-per-le-problematiche-legate-al-gioco-d-azzardo-tvnga-800-55-88-22>.]

::: {.da titolo="Nota interpretativa"}
Nel quadro analitico, la quarta dimensione ha due componenti. Il risparmio delle famiglie, remunerato a tassi vicini allo zero mentre i prezzi crescono di oltre il 5%, finanzia l'attività di intermediari che prestano a tassi molto più alti; la differenza alimenta utili che nel 2026 sono distribuiti in larga parte agli azionisti. Il credito anticipa il salario futuro per sostenere il consumo presente. L'azzardo è il caso limite: un trasferimento netto di reddito dai giocatori allo Stato e agli operatori, che nel primo trimestre cresce molto più dei salari e dei prezzi.
:::

# 3.5 Abitazione e rendita

## Indicatori

| Indicatore | Valore | Periodo | Fonte |
|:-------------------------------------------------------|:--------------------------------------|:------------|:-----------|
| Affitto medio richiesto, media italiana | 14,6 €/m² al mese (+1,8% su un anno) | III trim. | idealista |
| Affitto medio richiesto: Milano / Firenze / Torino | 22,4 / 21,7 / 13,5 €/m² al mese | III trim. | idealista |
| Prezzo medio richiesto delle abitazioni usate: Italia / Milano | 2.031 / 5.659 €/m² | III trim. | idealista |
| Residenti nel centro storico di Venezia e alla Giudecca | 47.652 | maggio | contatore civico |
| Alloggi di edilizia residenziale pubblica / di cui vuoti | 797.034 (2,3% delle abitazioni) / 61.300 | 2026 | Federcasa |
| Famiglie in graduatoria per un alloggio pubblico | oltre 650.000 | 2026 | Federcasa |
| Fondo per la morosità incolpevole | 22 mln € (2026), 20 mln € (2027) | | Piano casa |

Table: Abitazione: indicatori 2026.

Nel terzo trimestre l'affitto medio richiesto è di 14,6 euro al metro quadro al mese nella media italiana (+0,5% sul trimestre, +1,8% sull'anno), di 22,4 a Milano, di 21,7 a Firenze e di 13,5 a Torino, valore massimo per la città.^[Idealista, rapporto sugli affitti del terzo trimestre 2026: <https://www.idealista.it/news/node/466569>; per Milano: <https://www.idealista.it/news/node/471145>; La Nazione, ottobre 2026.] Per un appartamento di 60 metri quadri, il canone richiesto corrisponde a circa 1.344 euro al mese a Milano e 876 euro nella media nazionale (figura 9).

```{=latex}
\begin{figure}[H]
\centering
\begin{tikzpicture}[x=1cm,y=1cm]
\def\s{0.42}
\draw[line width=0.4pt, color=black!20] (0,0.25) -- (0,3.95);
\foreach \y/\c/\v/\l/\m in {3.5/Milano/22.4/{22,4}/{1.344}, 2.6/Firenze/21.7/{21,7}/{1.302}, 1.6/{Media italiana}/14.6/{14,6}/{876}, 0.7/Torino/13.5/{13,5}/{810}}{
  \node[anchor=east, font=\footnotesize, text=terrascura] at (-0.2,\y) {\c};
  \fill[verde, rounded corners=0.8mm] (0,\y-0.22) rectangle ({\v*\s},\y+0.22); \fill[verde] (0,\y-0.22) rectangle (0.12,\y+0.22);
  \node[anchor=west, font=\lexmedium\footnotesize, text=terrascura] at ({\v*\s+0.05},\y) {\l{} €/m²};
  \node[anchor=west, font=\footnotesize, text=grigio] at (11.4,\y) {circa \m{} € al mese per 60 m²};
}
\end{tikzpicture}
\caption{Affitto medio richiesto negli annunci, terzo trimestre 2026 (euro al metro quadro al mese). A destra, il canone mensile corrispondente per un appartamento di 60 metri quadri (elaborazione). Fonte: idealista, rapporto sugli affitti del terzo trimestre 2026.}
\end{figure}
```

## Eventi documentati: Venezia

A maggio 2026, in vista delle elezioni comunali del 24 e 25 maggio, il contatore civico esposto in una farmacia di campo San Bortolomio indica 47.652 residenti nel centro storico e alla Giudecca; erano più di 62.000 nel 2005 e più di 100.000 fino al 1977.^[Il Post, 22 maggio 2026: <https://www.ilpost.it/2026/05/22/venezia-elezioni-spopolamento-programma-candidati/>.] Il 17 dicembre il consiglio comunale approva il bilancio 2027-2029 con un emendamento che, dal 1° gennaio 2027, esenta dall'IMU le seconde e terze case del centro storico, della Giudecca e delle isole affittate a residenti con contratti a canone concordato nuovi o rinnovati, invece che ai turisti. Il Comune stima minori entrate per 660.000 euro in tre anni, da compensare in parte con la tassa di soggiorno, e non ha ancora definito le modalità di applicazione. Secondo l'associazione OCIO i residenti del centro storico sono ormai circa 47.000, meno della metà della fine degli anni Settanta.^[Il Post, 18 dicembre 2026: <https://www.ilpost.it/2026/12/18/venezia-imu-affitti-residenti-turisti/>.]

## Interventi normativi

Il decreto-legge 66 del 2026 («Piano casa»), convertito in legge all'inizio di luglio (legge 116 del 2026), punta a 100.000 alloggi in dieci anni, combinando risorse pubbliche, capitali privati e fondi europei, e al recupero di 60.000 alloggi popolari con circa un miliardo di euro fino al 2030.^[Senato della Repubblica, scheda dell'A.S. 1944: <https://www.senato.it/leggi-e-documenti/disegni-di-legge/scheda-ddl?did=60233>; QuiFinanza, luglio 2026: <https://quifinanza.it/mercato-immobiliare/piano-casa-approvato-luglio-2026/1006210/>; La Nazione, 22 giugno 2026.] Il 30 aprile il governo approva inoltre un disegno di legge sul rilascio degli immobili, che prevede per la morosità un ordine di rilascio entro 15 giorni dal ricorso e una penale pari all'1% del canone mensile per ogni giorno di ritardo. Da luglio è all'esame della commissione Giustizia del Senato, che ha approvato alcune modifiche; a dicembre l'esame è ancora in corso.^[PMI.it, 30 aprile 2026: <https://www.pmi.it/impresa/normativa/480957/sfratti-veloci-disegno-di-legge-in-senato.html>; ildiritto.it, «Ddl sfratti: verso procedure più rapide», 2026; Senato della Repubblica, scheda dell'A.S. 1896: <https://www.senato.it/leggi-e-documenti/disegni-di-legge/scheda-ddl?did=60131>; Diritto.it, 10 dicembre 2026: <https://www.diritto.it/sfratto-spese-condominiali-ddl-sgomberi/>.] Il governo lo presenta come una tutela per chi affitta; il sindacato degli inquilini Sicet lo contesta, ricordando che metà delle famiglie povere vive in affitto.^[Avvenire, 5 ottobre 2026.] La legge di bilancio per il 2027 riduce dal 10% al 5% la cedolare secca sui nuovi contratti a canone concordato stipulati nel 2027, e all'1% se l'inquilino ha meno di 36 anni alla firma.^[Il Post, 28 ottobre 2026: <https://www.ilpost.it/2026/10/28/disegno-di-legge-di-bilancio-2027-cosa-contiene/>; MF Milano Finanza, 29 dicembre 2026: <https://www.milanofinanza.it/news/manovra-2027-dal-senato-via-libera-definitivo-con-107-si-202612291310585001>.]

::: {.da titolo="Nota interpretativa"}
Nel quadro analitico, la quinta dimensione riguarda la rendita: il prezzo dell'abitazione dipende dal rendimento atteso dalla proprietà, compreso quello degli affitti turistici, e non dai salari di chi vi abita. Nel 2026 le misure pubbliche vanno in direzioni diverse: incentivi fiscali agli affitti per i residenti (Venezia, canone concordato), recupero degli alloggi popolari vuoti, procedure di sfratto più rapide. Le 61.300 case popolari vuote corrispondono a quasi un decimo delle famiglie in graduatoria (elaborazione).
:::

# 3.6 Lavoro di cura e servizi

## Indicatori

| Indicatore | Valore | Periodo | Fonte |
|:-------------------------------------------------------|:--------------------------------------|:------------|:-----------|
| Tasso di occupazione 15-64 anni: donne / uomini | 54,2% (+0,6 punti) / 71,8% | III trim. | Istat |
| Tasso di occupazione delle donne: Nord / Centro / Mezzogiorno | 63,4% / 60,4% / 38,0% | III trim. | Istat |
| Tasso di inattività delle donne / donne inattive 15-64 anni | 41,2% (−1,5 punti) / 7,595 milioni (−315.000) | III trim. | Istat |
| Donne inattive per motivi familiari | 2,842 milioni (−8,1%) | III trim. | Istat |
| Donne scoraggiate (non cercano lavoro perché ritengono di non trovarlo) | 471.000 (+9,9%) | III trim. | Istat |
| Tasso di disoccupazione: donne / uomini / donne di 25-34 anni | 7,6% / 5,7% / 11,6% | III trim. | Istat |
| Posti nei nidi / bambini sotto i 3 anni / copertura | circa 413.900 / 1.118.497 / 37% | 2026 | OCPI |
| Nati vivi | circa 259.000 (−1,7%) | gen.-set. | Istat |
| Spesa sanitaria pubblica sul PIL | 6,14% (6,27% nel 2022) | 2026 | Gimbe |
| Fondo sanitario nazionale | 142,9 mld € | 2026 | Gimbe |

Table: Lavoro di cura e servizi: indicatori 2026.

Nel terzo trimestre il tasso di occupazione delle donne fra 15 e 64 anni è del 54,2%, contro il 71,8% degli uomini; al Nord è del 63,4%, al Centro del 60,4%, nel Mezzogiorno del 38%, invariato rispetto a un anno prima (figura 10). Le donne inattive sono 7 milioni 595mila, 315.000 meno di un anno prima, e quelle inattive per motivi familiari 2 milioni 842mila (−8,1%). Aumentano però le donne scoraggiate (+9,9%) e la disoccupazione femminile sale al 7,6%, contro il 5,7% maschile; per le donne fra 25 e 34 anni è dell'11,6%, 2,9 punti più di un anno prima.^[Istat, «Il mercato del lavoro. III trimestre 2026», 11 dicembre 2026, cit. nel paragrafo 3.1; Orizzonte Scuola, 13 dicembre 2026: <https://www.orizzontescuola.it/donne-e-giovani-la-disoccupazione-sale-piu-che-per-gli-altri-tra-le-25-34enni-29-punti-in-un-anno-i-dati-istat/>.] A ottobre gli occupati crescono di 14.000 unità sul mese: più 56.000 uomini e meno 42.000 donne.^[Istat, «Occupati e disoccupati, ottobre 2026», cit. nel paragrafo 3.1; Affaritaliani, 2 dicembre 2026: <https://www.affaritaliani.it/economia/lavoro-crescono-gli-occupati-a-ottobre-ma-arrivano-brutte-notizie-per-le-donne.html>.]

```{=latex}
\begin{figure}[H]
\centering
\begin{tikzpicture}[x=1cm,y=1cm]
\definecolor{donne}{HTML}{23743C}\definecolor{uomini}{HTML}{D69E2E}
\def\s{0.12}
\draw[line width=0.4pt, color=black!20] (0,0.35) -- (0,5.05);
\node[anchor=east, align=right, text width=5.4cm, font=\footnotesize, text=terrascura] at (-0.2,4.6) {Uomini, Italia};
\fill[uomini, rounded corners=0.8mm] (0,4.38) rectangle ({71.8*\s},4.82); \fill[uomini] (0,4.38) rectangle (0.12,4.82);
\node[anchor=west, font=\lexmedium\footnotesize, text=terrascura] at ({71.8*\s+0.05},4.6) {71,8\%};
\node[anchor=east, align=right, text width=5.4cm, font=\footnotesize, text=terrascura] at (-0.2,3.7) {Donne, Italia};
\fill[donne, rounded corners=0.8mm] (0,3.48) rectangle ({54.2*\s},3.92); \fill[donne] (0,3.48) rectangle (0.12,3.92);
\node[anchor=west, font=\lexmedium\footnotesize, text=terrascura] at ({54.2*\s+0.05},3.7) {54,2\%};
\node[anchor=east, align=right, text width=5.4cm, font=\footnotesize, text=terrascura] at (-0.2,2.5) {Donne, Nord};
\fill[donne, rounded corners=0.8mm] (0,2.28) rectangle ({63.4*\s},2.72); \fill[donne] (0,2.28) rectangle (0.12,2.72);
\node[anchor=west, font=\lexmedium\footnotesize, text=terrascura] at ({63.4*\s+0.05},2.5) {63,4\%};
\node[anchor=east, align=right, text width=5.4cm, font=\footnotesize, text=terrascura] at (-0.2,1.6) {Donne, Centro};
\fill[donne, rounded corners=0.8mm] (0,1.38) rectangle ({60.4*\s},1.82); \fill[donne] (0,1.38) rectangle (0.12,1.82);
\node[anchor=west, font=\lexmedium\footnotesize, text=terrascura] at ({60.4*\s+0.05},1.6) {60,4\%};
\node[anchor=east, align=right, text width=5.4cm, font=\footnotesize, text=terrascura] at (-0.2,0.7) {Donne, Mezzogiorno};
\fill[donne, rounded corners=0.8mm] (0,0.48) rectangle ({38.0*\s},0.92); \fill[donne] (0,0.48) rectangle (0.12,0.92);
\node[anchor=west, font=\lexmedium\footnotesize, text=terrascura] at ({38.0*\s+0.05},0.7) {38,0\%};
\end{tikzpicture}
\caption{Tasso di occupazione delle persone fra 15 e 64 anni, terzo trimestre 2026: uomini e donne in Italia, donne nelle tre ripartizioni. Fonte: Istat, «Il mercato del lavoro. III trimestre 2026», 11 dicembre 2026.}
\end{figure}
```

Nei primi nove mesi del 2026 i nati sono circa 259.000, l'1,7% in meno dello stesso periodo del 2025 (dati provvisori).^[Istat, «Bilancio demografico mensile, settembre 2026», 17 dicembre 2026: <https://www.istat.it/sistema-informativo-6/bilancio-demografico-mensile-settembre-2026/>.] Nel 2026 la spesa sanitaria pubblica è pari al 6,14% del PIL, contro il 6,27% del 2022; secondo la Fondazione Gimbe, se il rapporto fosse rimasto al livello del 2022 la sanità pubblica avrebbe disposto di 18,8 miliardi in più fra il 2023 e il 2026. Il Fondo sanitario nazionale del 2026 è di 142,9 miliardi.^[Fondazione Gimbe, 9° Rapporto sul Servizio sanitario nazionale, presentato alla Camera il 6 ottobre 2026, in L'Espresso, 7 ottobre 2026: <https://lespresso.it/c/salute/2026/10/07/fondo-sanitario-nazionale-italia-dati-spesa-soldi-tagli-regioni-medici-personale-infermieri-rapporto-gimbe/65206>.]

## Eventi documentati: i posti nei nidi alla scadenza del PNRR

Il termine per raggiungere gli obiettivi del Piano nazionale di ripresa e resilienza (PNRR) è il 30 giugno 2026. Il ministero dell'Istruzione e del merito dichiara raggiunto l'obiettivo di oltre 150.000 nuovi posti fra asili nido e scuole dell'infanzia.^[ItaliaOggi, «Asili nido, raggiunti i 150mila posti, ma migliaia di interventi restano nel limbo», 2026: <https://www.italiaoggi.it/settori/scuola/asili-nido-raggiunti-i-150mila-posti-ma-migliaia-di-interventi-restano-nel-limbo-n8ql9yff>.] Nella versione originale del piano l'obiettivo era di 264.480 posti entro la fine del 2025; nel 2023 è stato ridotto a 150.480 posti entro giugno 2026 e nel novembre 2025 si è stabilito che fino a 35.000 di questi potessero derivare dalla ricostruzione di strutture esistenti. I posti effettivamente aggiuntivi previsti scendono così a 115.480, il 56% in meno dell'obiettivo iniziale. Secondo l'Osservatorio sui conti pubblici italiani, i posti di asilo nido nel 2026 sono circa 413.900, contro 350.307 nel 2021: 63.500 in più. La copertura raggiunge il 37% dei bambini sotto i tre anni, nove punti sopra il 2019, ma gran parte dell'aumento dipende dal calo delle nascite: fra il 2016 e il 2026 i posti crescono di circa 60.000, i bambini sotto i tre anni diminuiscono di circa 330.000. A progetti conclusi l'Umbria arriverebbe al 58%, la Campania e la Sicilia al 25% (figura 11).^[C. Amati, «Asili nido: quanti nuovi posti sono stati davvero creati?», Osservatorio sui conti pubblici italiani, 18 settembre 2026: <https://osservatoriocpi.unicatt.it/pubblicazioni/2026/asili-nido-quanti-nuovi-posti-sono-stati-davvero-creati.html>.]

```{=latex}
\begin{figure}[H]
\centering
\begin{tikzpicture}[x=1cm,y=1cm]
\def\s{0.17}
\draw[line width=0.4pt, color=black!20] (0,0.3) -- (0,5.15);
\draw[black!45, dashed, line width=0.6pt] ({33*\s},0.25) -- ({33*\s},5.3);
\node[anchor=south east, font=\scriptsize, text=grigio] at ({33*\s+0.08},5.3) {livello essenziale 2027: 33};
\draw[black!45, dashed, line width=0.6pt] ({45*\s},0.25) -- ({45*\s},5.3);
\node[anchor=south west, font=\scriptsize, text=grigio] at ({45*\s-0.08},5.3) {obiettivo UE 2030: 45};
\foreach \y/\c/\v/\col in {4.7/{Italia, 2019}/28/verde, 3.8/{Italia, 2026}/37/verde, 2.6/{Umbria, a progetti conclusi}/58/ocra, 1.7/{Campania, a progetti conclusi}/25/ocra, 0.8/{Sicilia, a progetti conclusi}/25/ocra}{
  \node[anchor=east, align=right, text width=5.4cm, font=\footnotesize, text=terrascura] at (-0.2,\y) {\c};
  \fill[\col, rounded corners=0.8mm] (0,\y-0.22) rectangle ({\v*\s},\y+0.22); \fill[\col] (0,\y-0.22) rectangle (0.12,\y+0.22);
  \node[anchor=west, font=\lexmedium\footnotesize, text=terrascura] at ({\v*\s+0.05},\y) {\v};
}
\fill[verde, rounded corners=0.5mm] (0,-0.35) rectangle (0.3,-0.05);
\node[anchor=west, font=\footnotesize, text=terrascura] at (0.4,-0.2) {valore rilevato};
\fill[ocra, rounded corners=0.5mm] (3.4,-0.35) rectangle (3.7,-0.05);
\node[anchor=west, font=\footnotesize, text=terrascura] at (3.8,-0.2) {valore previsto a progetti PNRR conclusi};
\end{tikzpicture}
\caption{Posti nei nidi ogni 100 bambini sotto i tre anni. Il valore 2019 è un'elaborazione (37 meno 9 punti); i valori regionali sono quelli previsti a progetti PNRR conclusi. Le linee tratteggiate indicano il livello essenziale fissato per il 2027 e l'obiettivo europeo per il 2030. Fonte: Osservatorio sui conti pubblici italiani, 18 settembre 2026.}
\end{figure}
```

## Interventi normativi

La legge fissa come livello essenziale una copertura dei nidi del 33% in ogni territorio entro il 2027;^[Istat, «Offerta di nidi e servizi integrativi per la prima infanzia», 2 febbraio 2026.] secondo le previsioni appena citate, Campania e Sicilia resterebbero sotto questa soglia anche a progetti conclusi. La legge di bilancio per il 2027 porta il congedo parentale retribuito all'80% da tre a quattro mesi (cinque per il secondo figlio, sei dal terzo) e aumenta il Fondo sanitario nazionale di 3,4 miliardi, compreso un miliardo già programmato, più 510 milioni l'anno nel 2027 e nel 2028 aggiunti durante l'esame. La carta per le spese sanitarie delle persone sopra i 75 anni prevista nel testo iniziale diventa un contributo una tantum di 300 euro, da richiedere entro il 31 maggio 2027 e accreditato sulla pensione, per chi nel 2025 ha avuto pensioni fino a 28.000 euro: circa 5,4 milioni di persone.^[Il Post, 28 ottobre 2026, cit. nel paragrafo 3.5; MF Milano Finanza, 29 dicembre 2026, cit. nel paragrafo 3.5; Quotidiano.net, dicembre 2026: <https://www.quotidiano.net/politica/dalla-sanita-alla-famiglia-la-guida-alla-manovra-izo3bckk>; Panorama, dicembre 2026: <https://www.panorama.it/attualita/economia/manovra-2027-da-quota-64-alla-rottamazione-tutte-le-novita-su-pensioni-fisco-e-bonus>.]

::: {.da titolo="Nota interpretativa"}
Nel quadro analitico, la sesta dimensione riguarda il costo della riproduzione della forza lavoro: la parte di lavoro di cura svolta gratuitamente in famiglia, quasi sempre da donne, o coperta da servizi pubblici insufficienti, consente salari più bassi di quelli che sarebbero necessari se la cura fosse interamente retribuita. Il 2026 presenta segnali in entrambe le direzioni: meno donne inattive per motivi familiari e più posti nei nidi, ma un'occupazione femminile ferma al 38% nel Mezzogiorno, una copertura dei nidi che migliora soprattutto per il calo delle nascite e un'incidenza della spesa sanitaria pubblica sul PIL inferiore a quella del 2022.
:::

# 3.7 Dati, attenzione e conoscenza

## Indicatori

| Indicatore | Valore | Periodo | Fonte |
|:-------------------------------------------------------|:--------------------------------------|:------------|:-----------|
| Utenti di internet con più di 16 anni che usano i social ogni settimana | 89,3% | inizio 2026 | We Are Social |
| Tempo medio giornaliero su TikTok dei suoi utenti | circa 1 ora e 30 minuti | inizio 2026 | We Are Social |
| Investimenti pubblicitari: web / televisione / quotidiani | +3,3% / −1,6% / −8,6% | gen.-ott. | Nielsen |
| Investimenti pubblicitari: periodici / radio / pubblicità esterna | −6,7% / −3,6% / +8,1% | gen.-ott. | Nielsen |
| Provvedimenti del Garante sui dati dei lavoratori (selezione) | n. 107 (24 febbraio), n. 342 (14 maggio); una sanzione di 120.000 € (gennaio) | 2026 | Garante |

Table: Dati, attenzione e conoscenza: indicatori 2026.

All'inizio del 2026 l'89,3% degli utenti di internet con più di 16 anni usa i social ogni settimana; chi usa TikTok vi trascorre in media circa un'ora e mezza al giorno.^[We Are Social e Meltwater, *Digital 2026*, Italia.] Nei primi dieci mesi gli investimenti pubblicitari sul web crescono del 3,3%, mentre diminuiscono sui quotidiani (−8,6%), sui periodici (−6,7%), alla radio (−3,6%) e in televisione (−1,6%); cresce la pubblicità esterna (+8,1%) (figura 12).^[Nielsen, in Teleborsa, 15 dicembre 2026, cit. nel paragrafo 3.3.]

```{=latex}
\begin{figure}[H]
\centering
\begin{tikzpicture}
\begin{axis}[rsbarre, width=11cm, height=6.2cm, xmin=-11.5, xmax=11.5,
  ytick={1,...,7},
  yticklabels={Quotidiani,Periodici,Radio,Televisione,Totale mercato,Web,Pubblicità esterna},
  rslab, bar shift=0pt]
\addplot[fill=verde, draw=none, nodes near coords align={left}] coordinates {(-8.6,1) [−8,6\,\%] (-6.7,2) [−6,7\,\%] (-3.6,3) [−3,6\,\%] (-1.6,4) [−1,6\,\%]};
\addplot[fill=verde, draw=none] coordinates {(3.3,6) [+3,3\,\%] (8.1,7) [+8,1\,\%]};
\addplot[fill=ocra, draw=none] coordinates {(0.4,5) [+0,4\,\%]};
\draw[black!45, line width=0.5pt] (axis cs:0,0.4) -- (axis cs:0,7.6);
\end{axis}
\end{tikzpicture}
\caption{Investimenti pubblicitari per mezzo, gennaio-ottobre 2026: variazione percentuale rispetto allo stesso periodo del 2025. Fonte: Nielsen, in Teleborsa, 15 dicembre 2026.}
\end{figure}
```

## Eventi documentati: i dati di chi lavora

Fra il 9 e il 12 febbraio 2026 il Garante per la protezione dei dati personali, con l'Ispettorato del lavoro e la Guardia di finanza, ispeziona il centro logistico di Amazon Italia Logistica a Passo Corese, in provincia di Rieti. Nelle schede individuali dei lavoratori sono presenti annotazioni in campi liberi su malattie, attività sindacale, vita privata e familiari; alcune telecamere sono collocate vicino ai bagni e alle aree di ristoro. Il 24 febbraio il Garante dispone in via d'urgenza la limitazione definitiva di quei trattamenti, con effetto immediato, estesa agli altri centri logistici che usano lo stesso sistema.^[Garante per la protezione dei dati personali, provvedimento n. 107 del 24 febbraio 2026: <https://www.garanteprivacy.it/home/docweb/-/docweb-display/print/10224050>; Diritto.it, 26 febbraio 2026.] Il 14 maggio il Garante vieta un sistema di intelligenza artificiale che analizzava i messaggi scambiati dai dipendenti sulla chat aziendale per stimarne lo stress: si tratta di informazioni che il datore di lavoro non può raccogliere, e il regolamento europeo sull'intelligenza artificiale vieta i sistemi di riconoscimento delle emozioni nei luoghi di lavoro.^[Garante per la protezione dei dati personali, provvedimento n. 342 del 14 maggio 2026, pubblicato il 28 maggio: <https://garanteprivacy.it/home/docweb/-/docweb-display/docweb/10255522>.] A gennaio il Garante sanziona con 120.000 euro un'azienda che controllava lo stile di guida di cinque dipendenti.^[Garante per la protezione dei dati personali, newsletter del 29 gennaio 2026.]

## Eventi documentati: l'accesso degli assistenti di intelligenza artificiale a WhatsApp

| Data | Fatto |
|:-------------|:------------------------------------------------------------------------------------|
| ott. 2025 | Meta modifica le condizioni di WhatsApp Business: dal 15 gennaio 2026 sono esclusi gli assistenti di intelligenza artificiale generalisti di terzi |
| 22 dic. 2025 | L'Autorità garante della concorrenza e del mercato adotta misure cautelari: sospensione delle nuove condizioni per l'Italia |
| 14 gen. 2026 | Meta esenta gli utenti con prefisso italiano, annunciando ricorso |
| 15 gen. 2026 | Fuori dall'Italia l'unico assistente disponibile su WhatsApp diventa Meta AI |
| mar. 2026 | Meta riapre l'accesso a pagamento; la Commissione europea lo considera un divieto di fatto |
| 15 apr. 2026 | La Commissione estende all'Italia il proprio procedimento |
| giu. 2026 | L'Autorità italiana chiude il proprio procedimento, non nel merito, perché la competenza è passata alla Commissione |
| 9 giu. 2026 | La Commissione impone a Meta misure provvisorie: accesso gratuito per gli assistenti concorrenti fino alla fine dell'indagine |

Table: Cronologia del caso sull'accesso degli assistenti di intelligenza artificiale a WhatsApp.

La tabella riassume la vicenda.^[Autorità garante della concorrenza e del mercato, comunicato sul caso A576, dicembre 2025: <https://en.agcm.it/en/media/press-releases/2025/12/A576>; Punto Informatico, gennaio 2026: <https://www.punto-informatico.it/whatsapp-chatbot-terzi-parti-consentiti-italia/>; Teleborsa, 8 giugno 2026: <https://www.teleborsa.it/News/2026/06/08/agcm-chiude-istruttoria-su-meta-ai-sara-antitrust-ue-a-decidere-su-abuso-di-posizione-dominante-259.html>; TuttoAndroid, 11 giugno 2026: <https://www.tuttoandroid.net/news/2026/06/11/unione-europea-meta-apertura-gratuita-whatsapp-ia-terze-parti-1157754/>; Commissione europea, comunicato del 9 giugno 2026 (IP/26/1276): <https://europa.eu/newsroom/ecpc-failover/pdf/ip-26-1276_en.pdf>.] Meta ha replicato alla decisione di giugno che essa consente a OpenAI e ad altre grandi imprese di usare gratuitamente WhatsApp Business, che è un servizio a pagamento.^[Avvenire, giugno 2026: <https://www.avvenire.it/lantitrust-ue-a-meta-ripristini-laccesso-gratuito-a-whatsapp-per-gli-assistenti-ia-concorrenti_109486>.]

::: {.da titolo="Nota interpretativa"}
Nel quadro analitico, la settima dimensione riguarda la trasformazione in merce dell'attenzione, dei dati personali e della conoscenza prodotta in comune. Il 2026 mostra tre aspetti: lo spostamento delle risorse pubblicitarie verso le piattaforme digitali; l'uso dei dati dei lavoratori come strumento di governo del lavoro, contrastato dai provvedimenti del Garante; il tentativo di chi controlla un canale di comunicazione molto diffuso di riservarsi il mercato degli assistenti di intelligenza artificiale, contrastato dalle autorità della concorrenza.
:::

# 3.8 Desideri e comportamenti

## Indicatori

| Indicatore | Valore | Periodo | Fonte |
|:-------------------------------------------------------|:--------------------------------------|:------------|:-----------|
| Giovani di 18-34 anni che riferiscono ansia o depressione / persone sopra i 65 anni | 35,2% / 23,5% | 2026 | Censis |
| Giovani di 18-34 anni che si sentono soli | 31,8% | 2026 | Censis |
| Pubblicità: finanza e assicurazioni / enti e istituzioni / farmaceutici e sanitari | +36,3% / +30,0% / +22,1% | gen.-ott. | Nielsen |
| Pubblicità, totale mercato | +0,4% | gen.-ott. | Nielsen |

Table: Desideri e comportamenti: indicatori 2026.

Secondo il 60° Rapporto Censis, presentato il 4 dicembre, il 35,2% dei giovani fra 18 e 34 anni riferisce di soffrire di ansia o depressione, contro il 23,5% delle persone sopra i 65 anni; il 31,8% dei giovani dichiara di sentirsi solo.^[Censis, 60° Rapporto sulla situazione sociale del Paese, 4 dicembre 2026.] Nei primi dieci mesi i settori che aumentano di più gli investimenti pubblicitari sono finanza e assicurazioni (+36,3%), enti e istituzioni (+30%) e prodotti farmaceutici e sanitari (+22,1%), a fronte di un mercato complessivo cresciuto dello 0,4% (figura 13).^[Nielsen, in Teleborsa, 15 dicembre 2026, cit. nel paragrafo 3.3.]

```{=latex}
\begin{figure}[H]
\centering
\begin{tikzpicture}
\begin{axis}[rsbarre, width=11cm, height=4.6cm, xmin=0, xmax=42,
  ytick={1,...,4},
  yticklabels={Finanza e assicurazioni,Enti e istituzioni,Farmaceutici e sanitari,Totale mercato},
  rslab, bar shift=0pt]
\addplot[fill=verde, draw=none] coordinates {(36.3,1) [+36,3\,\%] (30.0,2) [+30,0\,\%] (22.1,3) [+22,1\,\%]};
\addplot[fill=ocra, draw=none] coordinates {(0.4,4) [+0,4\,\%]};
\end{axis}
\end{tikzpicture}
\caption{Settori con la crescita più alta degli investimenti pubblicitari, gennaio-ottobre 2026, e totale del mercato: variazione percentuale rispetto allo stesso periodo del 2025. Fonte: Nielsen, in Teleborsa, 15 dicembre 2026.}
\end{figure}
```

## Eventi documentati: azzardo e calcio

Dal 2018 la legge vieta la pubblicità, anche indiretta, del gioco con vincite in denaro, comprese le sponsorizzazioni (decreto-legge 87 del 2018, articolo 9). Nella stagione 2025/26 alcuni club di Serie A espongono marchi che richiamano operatori di scommesse con un suffisso diverso; i legali dei club sostengono che si tratti di «siti di informazione» sulle scommesse e non di sponsor di scommesse (tabella 12).^[Avvenire, «Il calcio aggira il decreto Dignità: l'azzardo è il primo sponsor in Serie A», 22 aprile 2026, aggiornato il 22 giugno: <https://www.avvenire.it/attualita/il-calcio-aggira-il-decreto-dignita-lazzardo-e-il-primo-sponsor-in-serie-a_107408>.]

| Club | Marchio | Valore dell'accordo | Durata |
|:--------------|:--------------------------|:---------------------------------------------|:--------------|
| Inter | Betsson.sport | 27 milioni di euro a stagione | cinque anni |
| Roma | Eurobet.live | 13 milioni di euro l'anno, più 8 di bonus | fino al 2029 |
| Lazio | Polymarket | 22 milioni di dollari | fino al 2029 |

Table: Accordi di sponsorizzazione con marchi legati alle scommesse, Serie A 2025/26. Secondo Avvenire, Polymarket, piattaforma di scommesse su eventi, non ha una concessione per operare in Italia. Fonte: Avvenire, 22 aprile 2026.

Il 22 giugno la Federcalcio elegge presidente Giovanni Malagò, il cui programma definisce le scommesse sportive una «risorsa di sistema» e chiede che una parte del valore generato torni al calcio, rivedendo il divieto.^[Calcio e Finanza, 22 giugno 2026: <https://www.calcioefinanza.it/2026/06/22/malago-programma-figc-dettagli-proposte/>; Casinos.com, 24 giugno 2026: <https://www.casinos.com/it/news/malago-figc-decreto-dignita-mirino-valore-betting-calcio>.] A dicembre la Federcalcio cambia di nuovo presidente; fra gli obiettivi dichiarati dai proprietari dei club resta una percentuale sugli incassi delle scommesse.^[Avvenire, 14 dicembre 2026: <https://www.avvenire.it/figc-galliani-e-stato-eletto-presidente-ha-sconfitto-malago_117161>; L'Espresso, 17 dicembre 2026: <https://lespresso.it/c/politica/2026/12/17/figc-forza-italia-si-riprende-il-pallone-cosa-fara-galliani/66531>.] Nella stessa Serie A la Cremonese non ha sponsor legati alle scommesse e ha promosso una campagna contro il gioco d'azzardo patologico; in Inghilterra, dalla stagione 2026/27, i club della Premier League non espongono più marchi di scommesse sul fronte della maglia.^[Avvenire, 22 aprile 2026, cit.]

::: {.da titolo="Nota interpretativa"}
Nel quadro analitico, l'ottava dimensione riguarda l'interiorizzazione delle richieste del sistema come desideri propri. I dati del 2026 non misurano direttamente questo processo, ma ne documentano alcuni strumenti: l'investimento crescente nella pubblicità di prodotti finanziari, l'associazione fra il calcio, luogo di appartenenza per molti giovani, e i marchi delle scommesse, la pressione per allentare un divieto di legge. Il dato Censis sul disagio dei giovani ha cause molteplici e non può essere attribuito a questi fattori.
:::

# 3.9 Norme, fisco e istituzioni

## Indicatori

| Reddito o imponibile | Aliquota nel 2026 |
|:----------------------------------------------------------|:------------------------------------------|
| Redditi IRPEF (lavoro dipendente, pensioni e altri) fino a 28.000 € | 23% |
| Redditi IRPEF da 28.000 a 50.000 € | 33% (35% fino al 2025) |
| Redditi IRPEF oltre 50.000 € | 43% |
| Affitti con cedolare secca: libero mercato / canone concordato | 21% / 10% |
| Redditi finanziari (in prevalenza) / interessi dei titoli di Stato | 26% / 12,5% |
| Autonomi in regime forfettario (ricavi fino a 85.000 €) | 15% (5% nei primi anni di attività) su un reddito calcolato in percentuale dei ricavi |

Table: Struttura delle principali aliquote nel 2026. Fonti: legge di bilancio per il 2026 (legge 199 del 2025) e normativa vigente.

Nel 2026 i redditi da lavoro dipendente e da pensione sono tassati con l'IRPEF progressiva, con aliquote dal 23% al 43%; altri redditi hanno aliquote proporzionali più basse (tabella 13).

Il 28 ottobre il governo presenta il disegno di legge di bilancio per il 2027, di 26 miliardi di euro. Le principali misure sono: l'estensione dell'aliquota del 33% ai redditi fino a 55.000 euro per il solo 2027, con un beneficio massimo stimato di 500 euro l'anno e un costo di 1,2 miliardi; l'innalzamento da 85.000 a 100.000 euro del limite di ricavi del regime forfettario; la riduzione della cedolare secca a canone concordato (paragrafo 3.5); le misure per sanità e famiglie citate nel paragrafo 3.6; 14,4 miliardi di investimenti per energia e difesa. Le coperture indicate sono 5 miliardi da banche e assicurazioni, insieme al raddoppio della tassa sulle transazioni finanziarie,^[MF Milano Finanza, 30 ottobre 2026: <https://www.milanofinanza.it/news/manovra-2027-nella-prima-bozza-raddoppio-della-tobin-tax-202610301950253836>.] 1,2 miliardi da tagli ai ministeri, 720 milioni dal settore dei giochi e 700 milioni dalle società dell'energia; la parte principale è finanziata in deficit, come concordato con la Commissione europea per energia e difesa (figura 14).^[Il Post, 28 ottobre 2026, cit. nel paragrafo 3.5.] Altre fonti stimano il contributo del settore finanziario fra 5,5 e 6 miliardi.^[Il Sole 24 Ore, ottobre 2026: <https://en.ilsole24ore.com/art/irpef-giovani-partite-iva-anziani-e-banche-tutte-novita-manovra-AJDVCRxB>.]

```{=latex}
\begin{figure}[H]
\centering
\begin{tikzpicture}
\begin{axis}[rsbarre, width=11cm, height=4.6cm, xmin=0, xmax=6.2,
  ytick={1,...,4},
  yticklabels={Banche e assicurazioni,Tagli ai ministeri,Settore dei giochi,Società dell'energia},
  rslab]
\addplot[fill=verde, draw=none] coordinates {(5.0,1) [5,0 mld €] (1.2,2) [1,2 mld €] (0.72,3) [720 mln €] (0.70,4) [700 mln €]};
\end{axis}
\end{tikzpicture}
\caption{Disegno di legge di bilancio per il 2027: coperture indicate diverse dall'indebitamento (miliardi di euro). Valori del testo presentato dal governo a ottobre: durante l'esame alla Camera la forma del contributo di banche e assicurazioni è cambiata, e altre fonti indicano valori diversi (testo e Appendice B). Fonte: Il Post, 28 ottobre 2026.}
\end{figure}
```

Durante l'esame alla Camera il governo sostituisce l'aumento di tre punti dell'IRES per banche e assicurazioni con un rinvio delle deduzioni: oltre una franchigia di 730.000 euro, il 23% delle spese amministrative e degli ammortamenti non si può dedurre subito e si recupera nei sette anni successivi. Il raddoppio della tassa sulle transazioni finanziarie resta.^[Quotidiano.net, 16 dicembre 2026: <https://www.quotidiano.net/politica/il-governo-risparmia-le-banche-730496e7>; Sky TG24, 22 dicembre 2026: <https://tg24.sky.it/economia/2026/12/22/tobin-tax-raddoppia-manovra-2027>.] Secondo gli analisti di Equita il gettito del 2027 aumenta di circa 550 milioni rispetto alla prima versione, ma in parte è un anticipo che le imprese recuperano negli anni seguenti.^[Teleborsa, 16 dicembre 2026: <https://www.teleborsa.it/DettaglioNews/149_2026-12-16_TLB/Manovra-salta-laumento-IRES-ma-le-banche-pagano-di-pi-Analisti-impatto-anticipato-poi-recuperato.html>.] La Camera approva il testo il 22 dicembre con 210 voti favorevoli e 139 contrari; il Senato lo approva in via definitiva il 29 dicembre, senza modifiche, con 107 voti favorevoli e 60 contrari; in entrambe le Camere il governo ha posto la fiducia.^[Il Post, 22 dicembre 2026: <https://www.ilpost.it/2026/12/22/approvazione-camera-legge-di-bilancio-2027/>; Il Post, 29 dicembre 2026: <https://www.ilpost.it/2026/12/29/legge-bilancio-2027-approvata-senato/>.] Nel testo definitivo la soglia di 100.000 euro del regime forfettario vale per le imposte sui redditi, mentre per l'IVA resta a 85.000; le voci di spesa maggiori sono la difesa (4,4 miliardi) e l'energia (3,8).^[FiscoeTasse, 29 dicembre 2026: <https://www.fiscoetasse.com/new-rassegna-stampa/4473-legge-di-Bilancio-2027-approvata-tutte-le-principali-novita.html>; Il Post, 29 dicembre 2026, cit.]

Fra gli altri interventi dell'anno:

- il **decreto-legge 62 del 2026** sul «salario giusto», convertito dalla legge 112 del 2026, non fissa una soglia oraria minima e prende come riferimento il trattamento economico complessivo dei contratti collettivi più rappresentativi; la Camera esamina una proposta di legge di iniziativa popolare sul salario minimo (C. 2179);^[Camera dei deputati, Servizio Studi, dossier «Disposizioni per l'istituzione del salario minimo», 8 aprile 2026: <https://documenti.camera.it/leg19/dossier/testi/LA0222.htm>.]
- il pacchetto europeo **«Omnibus I»**, in vigore dal 18 marzo 2026, restringe la direttiva sul dovere di diligenza nelle filiere alle imprese con più di 5.000 dipendenti e 1,5 miliardi di fatturato, ne rinvia l'applicazione al 2029 ed elimina la responsabilità civile armonizzata a livello europeo;^[Voto del Parlamento europeo del 16 dicembre 2025 e del Consiglio del 24 febbraio 2026.]
- sul **blocco stradale**, introdotto come reato dal decreto sicurezza del 2025 (decreto-legge 48, convertito dalla legge 80, articolo 14), a giugno 2026 la procura di Torino solleva dubbi di legittimità costituzionale;
- al **referendum costituzionale** sulla giustizia del 22 e 23 marzo 2026, che non richiedeva un quorum, l'affluenza è del 58,9%, quasi 28 milioni di votanti, contro il 30,6% dei referendum abrogativi del giugno 2025; prevale il No con il 53,7%.^[Il Giorno, 23 marzo 2026: <https://www.ilgiorno.it/politica/referendum-risultati-no-si-bocciata-riforma-nordio-kpvukuhu>; La Sicilia, 23 marzo 2026.]

::: {.da titolo="Nota interpretativa"}
Nel quadro analitico, la nona dimensione riguarda il quadro normativo che rende ordinarie le altre richieste. Nella struttura del prelievo del 2026 i redditi da lavoro dipendente sono tassati con aliquote progressive fino al 43%, mentre i redditi da locazione, finanziari e degli autonomi in regime forfettario hanno aliquote proporzionali più basse. I sostenitori di questi regimi ne richiamano la semplicità e l'effetto di emersione dei redditi; i critici, la disparità di trattamento fra redditi uguali e l'incentivo al sommerso. Sul salario minimo, il governo presenta il riferimento ai contratti collettivi come valorizzazione della contrattazione; i sostenitori di una soglia legale osservano che i contratti più deboli restano scoperti. Le stesse istituzioni, nel 2026, hanno adottato anche misure di segno opposto (paragrafi 3.1, 3.3, 3.7 e 3.10): il quadro normativo è un campo conteso.
:::

# 3.10 Filiere e lavoro migrante

## Indicatori

| Indicatore | Valore | Periodo | Fonte |
|:-------------------------------------------------------|:--------------------------------------|:------------|:-----------|
| Importazioni del sistema moda (tessile, abbigliamento, pelle e calzature, gioielleria, montature per occhiali) | 28.969 mln € (+0,3%) | gen.-ago. | MAECI |
| Importazioni dalla Cina / quota sul totale | 4.522 mln € / 15,6% | gen.-ago. | MAECI |
| Importazioni da Bangladesh / Turchia / India | 965 / 922 / 831 mln € | gen.-ago. | MAECI |
| Paga oraria di un bracciante sfruttato, provincia di Latina / paga contrattuale | circa 5 € / circa 9 € | 2026 | Eurispes |

Table: Filiere e lavoro migrante: indicatori 2026.

Fra gennaio e agosto del 2026 l'Italia importa prodotti del sistema moda (tessile, abbigliamento, pelle e calzature, gioielleria e montature per occhiali) per 29 miliardi di euro, lo 0,3% in più dello stesso periodo del 2025 (dati provvisori). Il primo paese fornitore è la Cina, con 4,52 miliardi (15,6%); fuori dall'Unione europea seguono il Bangladesh (965 milioni), la Turchia (922) e l'India (831) (figura 15).^[Osservatorio economico del Ministero degli Affari esteri e della cooperazione internazionale, «Interscambio settoriale: moda», novembre 2026: <https://www.infomercatiesteri.it/public/osservatorio/interscambio-commerciale-settoriale/Interscambio_Settoriale_%20Moda_25_11_2026_1795591042.pdf>.]

```{=latex}
\begin{figure}[H]
\centering
\begin{tikzpicture}
\begin{axis}[rsbarre, width=11cm, height=7.4cm, xmin=0, xmax=5500,
  ytick={1,...,10},
  yticklabels={Cina,Francia,Spagna,Germania,Paesi Bassi,Belgio,Bangladesh,Turchia,India,Romania},
  rslab, bar shift=0pt, legend style={at={(0.98,0.02)},anchor=south east}]
\addplot[fill=verde, draw=none, area legend] coordinates {(4522,1) [4.522] (965,7) [965] (922,8) [922] (831,9) [831]};
\addlegendentry{paesi extra Unione europea}
\addplot[fill=ocra, draw=none, area legend] coordinates {(3484,2) [3.484] (2740,3) [2.740] (2057,4) [2.057] (1724,5) [1.724] (1024,6) [1.024] (804,10) [804]};
\addlegendentry{paesi dell'Unione europea}
\end{axis}
\end{tikzpicture}
\caption{Importazioni italiane del sistema moda per paese di provenienza, gennaio-agosto 2026 (milioni di euro, dati provvisori; primi dieci paesi). Fonte: Osservatorio economico MAECI, «Interscambio settoriale: moda», novembre 2026, tabella 4B.}
\end{figure}
```

## Eventi documentati

**Agricoltura.** L'8 luglio 2026 la Corte d'assise di Latina condanna in primo grado a 16 anni, per omicidio volontario con dolo eventuale, il datore di lavoro di Satnam Singh, bracciante indiano di 31 anni morto il 19 giugno 2024 dopo un infortunio sul lavoro. Satnam lavorava senza contratto e senza permesso di soggiorno; secondo la ricostruzione dell'accusa, accolta dalla sentenza, dopo l'infortunio non furono chiamati i soccorsi. La difesa ha annunciato appello; un secondo processo, per intermediazione illecita e sfruttamento del lavoro, è in corso.^[Il Post, 8 luglio 2026; Domani; Open; AGI. La condanna non è definitiva.] A fine ottobre uno studio dell'Eurispes sui dieci anni della legge contro il caporalato stima che nel 2026, nella provincia di Latina, un bracciante sfruttato percepisca circa 5 euro l'ora (circa 4 nel 2021), contro circa 9 previsti dal contratto (figura 16).^[Eurispes, «Caporalato. A dieci anni dalla legge 199/2016», in ItaliaOggi, 28 ottobre 2026: <https://www.italiaoggi.it/economia-e-politica/caporalato-i-numeri-dello-sfruttamento-ammanco-erariale-tra-6-3-e-9-4-miliardi-di-euro-wasm0duz>.] Il 9 giugno l'Ispettorato nazionale del lavoro avvia, con INPS, INAIL e Carabinieri, una campagna straordinaria di controlli in agricoltura per l'estate.^[INPS, 6 agosto 2026: <https://www.inps.it/it/it/inps-comunica/notizie/dettaglio-news-page.news.2026.08.caporalato-l-istituto-in-campo-nella-vigilanza-estiva-straordinaria.html>.] A novembre, nella Tuscia, i carabinieri trovano venti braccianti alloggiati in condizioni estreme e arrestano tre persone.^[Quotidiano.net, 17 novembre 2026: <https://www.quotidiano.net/roma/braccianti-sfruttati-arresti-caporalato-tuscia-qc344pr9>.]

```{=latex}
\begin{figure}[H]
\centering
\begin{tikzpicture}[x=1cm,y=1cm]
\def\s{1.05}
\draw[line width=0.4pt, color=black!20] (0,-0.15) -- (0,2.15);
\node[anchor=east, align=right, text width=4.8cm, font=\footnotesize, text=terrascura] at (-0.2,1.55) {Paga prevista dal contratto};
\fill[neutro, rounded corners=0.8mm] (0,1.3) rectangle ({9*\s},1.8); \fill[neutro] (0,1.3) rectangle (0.12,1.8);
\node[anchor=west, font=\lexmedium\footnotesize, text=terrascura] at ({9*\s+0.05},1.55) {circa 9 euro};
\node[anchor=east, align=right, text width=4.8cm, font=\footnotesize, text=terrascura] at (-0.2,0.45) {Paga di fatto di un bracciante sfruttato};
\fill[verde, rounded corners=0.8mm] (0,0.2) rectangle ({5*\s},0.7); \fill[verde] (0,0.2) rectangle (0.12,0.7);
\node[anchor=west, font=\lexmedium\footnotesize, text=terrascura] at ({5*\s+0.05},0.45) {circa 5 euro};
\end{tikzpicture}
\caption{Paga oraria nei campi della provincia di Latina nel 2026: paga contrattuale e paga di fatto di un bracciante sfruttato (euro all'ora, valori approssimati). Fonte: Eurispes, «Caporalato. A dieci anni dalla legge 199/2016», ottobre 2026.}
\end{figure}
```

**Moda.** All'inizio del 2026 il tribunale di Firenze dispone per un anno l'amministrazione giudiziaria di Piazza Italia, catena di abbigliamento a basso prezzo, per avere «agevolato», per «colpevole inerzia e mancata vigilanza», lo sfruttamento del lavoro nella propria filiera.^[L'Indipendente, 18 marzo 2026: <https://www.lindipendente.online/2026/03/18/altre-due-grandi-aziende-della-moda-italiana-sono-indagate-per-caporalato/>.] A marzo la procura di Milano chiede il controllo giudiziario per due aziende lombarde dell'abbigliamento che, secondo l'accusa, si servivano di un laboratorio di Garbagnate Milanese con orari eccessivi, paghe inferiori ai minimi contrattuali e alloggi degradanti; il 28 marzo il giudice per le indagini preliminari respinge la richiesta.^[Ivi; Il Giorno, 28 marzo 2026.] Ad aprile il tribunale di Milano revoca in anticipo l'amministrazione giudiziaria di Loro Piana, disposta nel luglio 2025, dopo gli interventi correttivi della società.^[Il Giorno, 17 aprile 2026: <https://www.ilgiorno.it/milano/cronaca/loro-piana-tribunale-revoca-lamministrazione-giudiziaria-caporalato-aqvgt8d6>.] Sono misure di prevenzione, non condanne, e la loro applicazione è valutata caso per caso.

## Interventi normativi e accordi

Il reato di intermediazione illecita e sfruttamento del lavoro (articolo 603-bis del codice penale), rafforzato dalla legge 199 del 2016, compie dieci anni ed è la base dei procedimenti citati. L'accordo internazionale legalmente vincolante fra marchi e sindacati globali per la sicurezza delle fabbriche tessili, nato dopo il crollo del Rana Plaza in Bangladesh nel 2013, conta nel 2026 circa 300 marchi firmatari.^[International Accord, «300 Brands Sign the International Accord for Continued Worker Health and Safety»: <https://internationalaccord.org/?p=32796>; «13 Years after Rana Plaza», 24 aprile 2026: <https://internationalaccord.org/?p=32390>.] Dal 14 dicembre 2027 il regolamento europeo 2024/3015 vieterà di immettere sul mercato dell'Unione, o di esportare, prodotti ottenuti in tutto o in parte con lavoro forzato.^[Regolamento (UE) 2024/3015 del 27 novembre 2024: <https://eur-lex.europa.eu/eli/reg/2024/3015/oj>.]

::: {.da titolo="Nota interpretativa"}
Nel quadro analitico, la decima dimensione riguarda l'allungamento delle catene produttive fino a luoghi e condizioni di lavoro che chi compra non vede; Marx chiamava feticismo delle merci il fatto che i rapporti fra persone appaiano come rapporti fra cose. I casi del 2026 mostrano che la distanza non è solo geografica: lo sfruttamento documentato riguarda campi a un'ora da Roma e laboratori nell'area metropolitana di Milano, e riguarda non solo il lusso ma anche l'abbigliamento a basso prezzo. Il lavoro coinvolto è spesso quello di persone straniere, più ricattabili per la condizione amministrativa o per la mancanza di alternative.
:::

::: {.parte numero="4" titolo="Discussione"}
Lettura d'insieme, letture alternative, limiti dello studio.
:::

# 4.1 Lettura d'insieme

Questo paragrafo e il successivo contengono un'interpretazione nel quadro analitico del capitolo 1, non risultati.

Letti insieme, gli indicatori del 2026 descrivono le condizioni del circuito del capitale (figura 1) in una fase di inflazione in ripresa. Il tempo di lavoro è venduto a un prezzo che, dalla primavera, cresce meno dei prezzi al consumo (paragrafo 3.1), mentre la proprietà dei mezzi di produzione e della ricchezza resta concentrata (3.2). La realizzazione del valore avviene con una spesa che cresce in valore e diminuisce in volume, sostenuta dal credito rateale e dalla pubblicità (3.3). Il sistema finanziario remunera poco il risparmio delle famiglie e registra utili elevati, e l'azzardo trasferisce ogni trimestre miliardi di euro dai giocatori allo Stato e agli operatori (3.4). Il costo dell'abitazione (3.5) e quello della cura (3.6) gravano sui salari in modo diverso per territorio e per genere. Attenzione e dati diventano risorse contese fra piattaforme e autorità pubbliche (3.7), la formazione dei desideri passa anche per lo sport (3.8), il quadro normativo è oggetto di scelte di segno diverso (3.9), e una parte delle filiere si regge su lavoro sottopagato, anche in Italia (3.10).

Il 2026 non presenta solo segnali in questa direzione. La tabella 15 classifica, per ciascuna dimensione, i segnali di aggravamento e quelli di attenuazione osservati nell'anno, dal punto di vista di chi vive di lavoro dipendente. La classificazione è un giudizio degli autori.

| Dimensione | Segnali di aggravamento | Segnali di attenuazione |
|:---------------|:------------------------------------------|:------------------------------------------|
| Tempo | Retribuzioni contrattuali sotto l'inflazione dal secondo trimestre; denunce di infortunio mortale +3,2% e di malattia professionale +15,8% in dieci mesi | Presunzione di lavoro subordinato per le piattaforme dal 2 dicembre; controllo giudiziario sulle piattaforme di consegna |
| Proprietà | Ricchezza concentrata (60,4% al 10% più ricco); a Cassino 56 giornate lavorate in nove mesi | Azionariato popolare per la cooperativa nata dalla GKN (avvio della produzione non confermato) |
| Consumi | Inflazione al 5,4% a novembre; vendite alimentari in calo in volume | Diritto alla riparazione dal 22 ottobre |
| Credito | Conti correnti allo 0,40% e credito al consumo al 10,8%; azzardo +17% nel primo trimestre | Nuove regole sul credito ai consumatori dal 20 novembre |
| Abitazione | Affitti richiesti a 22,4 €/m² a Milano; disegno di legge per sfratti più rapidi | Esenzione IMU a Venezia per chi affitta ai residenti; piano di recupero di 60.000 alloggi popolari |
| Cura | Occupazione femminile al 38% nel Mezzogiorno; spesa sanitaria pubblica in calo sul PIL rispetto al 2022 | 63.500 posti nido in più dal 2021; meno donne inattive per motivi familiari |
| Dati | Tentativo di escludere gli assistenti concorrenti da WhatsApp | Provvedimenti del Garante sui dati dei lavoratori; misure provvisorie della Commissione europea |
| Desideri | Marchi legati alle scommesse sulle maglie di Serie A; pressioni per rivedere il divieto di pubblicità | Il divieto resta in vigore; un club di Serie A senza sponsor di scommesse promuove una campagna contro il gioco patologico |
| Norme | Nessuna soglia salariale minima per legge; obblighi europei di diligenza ridotti | Proposta popolare sul salario minimo all'esame della Camera; affluenza al 58,9% nel referendum di marzo |
| Filiere | Paga di fatto di circa 5 €/h nei campi di Latina | Condanna di primo grado per la morte di Satnam Singh; controlli straordinari; amministrazione giudiziaria di una catena di abbigliamento |

Table: Segnali di aggravamento e di attenuazione nel 2026, per dimensione. Classificazione interpretativa degli autori; i dati e le fonti sono nel capitolo 3.

# 4.2 Letture alternative

Per ciascuna delle obiezioni più rilevanti si indicano gli elementi che la sostengono e una valutazione. In questo paragrafo si usano anche dati di anni precedenti quando sono gli unici disponibili, e lo si segnala.

**Il 2026 è un anno positivo per il lavoro.** *Elementi a sostegno:* a ottobre gli occupati sono 152.000 più di un anno prima, con una crescita concentrata sui contratti a tempo indeterminato (+181.000) e un calo di quelli a termine (−60.000); le donne inattive diminuiscono.^[Istat, «Occupati e disoccupati, ottobre 2026», cit. nel paragrafo 3.1.] *Valutazione:* l'aumento dell'occupazione è un dato solido, ma si accompagna a retribuzioni che crescono meno dei prezzi e, nel terzo trimestre, a 264.000 disoccupati in più, soprattutto donne e giovani.

**La disuguaglianza in Italia non è eccezionale.** *Elementi a sostegno:* nel confronto europeo la concentrazione della ricchezza in Italia è simile a quella della Germania: secondo dati della Banca centrale europea, all'inizio del 2025 il 10% più ricco possedeva il 60,3% della ricchezza netta in Italia e il 60,5% in Germania (dato del 2025: non esiste ancora un confronto europeo del 2026).^[Euronews, 12 settembre 2025, su dati BCE: <https://it.euronews.com/2025/09/12/disuguaglianza-di-ricchezza-in-europa-quali-sono-i-paesi-con-la-distribuzione-piu-iniqua>.] La proprietà diffusa della casa protegge molte famiglie. *Valutazione:* la seconda dimensione riguarda la proprietà dei mezzi di produzione più che la ricchezza in generale; secondo l'ultimo studio disponibile della Banca d'Italia, con dati fino al 2022, oltre il 95% delle azioni e delle partecipazioni delle famiglie appartiene al 10% più ricco.^[Banca d'Italia, *Questioni di economia e finanza* n. 836 (2024): <https://www.bancaditalia.it/pubblicazioni/qef/2024-0836/QEF_836_24.pdf>.]

**Il prelievo è già fortemente progressivo.** *Elementi a sostegno:* secondo l'Osservatorio sulle entrate fiscali di Itinerari Previdenziali, presentato nel settembre 2026 sui redditi del 2024, il 18,78% dei contribuenti, con redditi dichiarati superiori a 35.000 euro, versa circa il 65% dell'IRPEF.^[Teleborsa, 24 settembre 2026: <https://www.teleborsa.it/DettaglioNews/161_2026-09-24_TLB/Irpef-il-1878-dei-contribuenti-versa-il-65-dellimposta.html>.] *Valutazione:* la progressività riguarda soprattutto i redditi soggetti a ritenuta; redditi da locazione, finanziari e forfettari hanno aliquote proporzionali più basse, e lo stesso centro studi propone di abolire il regime forfettario perché a suo giudizio favorisce il sommerso.^[LaPresse, 24 settembre 2026: <https://www.lapresse.it/economia/2026/09/24/irpef-8-milioni-pagano-il-65-24-milioni-di-italiani-non-dichiarano-redditi/>.] La concentrazione del gettito riflette anche il livello basso di molte retribuzioni.

**Gli infortuni, in rapporto agli occupati, diminuiscono nel lungo periodo.** *Elementi a sostegno:* nel 2026 le denunce di infortunio sono 1.502 ogni 100.000 occupati, contro 1.688 nel 2019 (−11%).^[Il Sole 24 Ore Radiocor, 7 dicembre 2026, cit. nel paragrafo 3.1.] *Valutazione:* è un miglioramento reale; nel 2026, tuttavia, la mortalità denunciata in rapporto agli occupati sale (da 2,36 a 2,42 ogni 100.000 nei primi nove mesi) e le malattie professionali denunciate crescono del 15,8%.

**Credito e gioco sono scelte libere.** *Elementi a sostegno:* nessuno è obbligato a indebitarsi o a giocare, e il credito può rispondere a bisogni reali. *Valutazione:* le scelte avvengono dentro un'offerta che ne promuove attivamente l'uso, come il pagamento rateale proposto al momento dell'acquisto; nel primo trimestre del 2026 la perdita netta dei giocatori cresce del 25% e lo Stato, che regola il settore anche a tutela dei giocatori, ne trae entrate rilevanti (2,68 miliardi).

**Il lavoro tramite piattaforma è flessibile e molti rider preferiscono l'autonomia.** *Elementi a sostegno:* una parte dei rider preferisce il lavoro autonomo, e nel settembre 2026 il giudice ha respinto l'assunzione generalizzata. *Valutazione:* la presunzione introdotta dal decreto legislativo 208 del 2026 non vieta il lavoro autonomo: quando la piattaforma dirige e controlla la prestazione, fa presumere un rapporto subordinato, salvo prova contraria.

**I servizi digitali gratuiti hanno un grande valore per gli utenti.** *Elementi a sostegno:* messaggistica, mappe e motori di ricerca hanno un valore d'uso elevato. *Valutazione:* il rapporto non discute il valore d'uso, ma il controllo dei servizi e la ripartizione dei loro frutti; il caso di WhatsApp mostra che chi controlla il canale può tentare di escludere i concorrenti.

**Le filiere globali hanno ridotto la povertà.** *Elementi a sostegno:* l'integrazione commerciale ha accompagnato una forte riduzione della povertà estrema, soprattutto in Asia, come documentano da anni i rapporti della Banca mondiale. *Valutazione:* il rapporto non discute l'esistenza delle filiere globali ma le condizioni di lavoro documentate al loro interno; i casi del 2026 mostrano inoltre che lo sfruttamento riguarda anche filiere interamente italiane.

**Gli affitti crescono perché gli sfratti sono lenti e la morosità è un rischio.** *Elementi a sostegno:* è l'argomento del disegno di legge sul rilascio degli immobili; il rischio di morosità spinge alcuni proprietari verso gli affitti brevi o a lasciare vuote le abitazioni. *Valutazione:* la durata delle procedure è un fattore riconosciuto; nel 2026 allo stesso problema si rivolgono anche strumenti diversi dalla riduzione delle tutele degli inquilini, come il canone concordato e gli incentivi ad affittare ai residenti (Venezia), mentre l'offerta pubblica resta limitata al 2,3% delle abitazioni.

**Le aziende della moda coinvolte hanno rimediato, e i giudici non sempre accolgono le richieste dell'accusa.** *Elementi a sostegno:* nel 2026 un'amministrazione giudiziaria è stata revocata in anticipo dopo gli interventi correttivi e una richiesta di controllo giudiziario è stata respinta. *Valutazione:* questi esiti indicano che i controlli producono correzioni e che le garanzie operano; i casi emergono tuttavia solo in presenza di inchieste.

**Le banche contribuiscono già, e la manovra chiede loro di più.** *Elementi a sostegno:* la legge di bilancio per il 2027 chiede a banche e assicurazioni fra 5 e 6 miliardi nel 2027, secondo le stime, oltre alle imposte ordinarie. *Valutazione:* il contributo va confrontato con utili di oltre 22,5 miliardi in nove mesi per le sole cinque maggiori banche. Nella legge approvata l'aumento dell'IRES è sostituito da deduzioni rinviate, che le imprese recuperano negli anni successivi: una parte del gettito del 2027 è quindi un anticipo. Il precedente del 2023, quando l'imposta sugli «extraprofitti» fu sostituita per legge da un accantonamento senza gettito, suggerisce di verificare il gettito effettivo.^[Il Post, 14 novembre 2023: <https://www.ilpost.it/2023/11/14/banche-tassa-extraprofitti-riserve/>; Fanpage: <https://www.fanpage.it/politica/il-governo-ammette-che-con-la-tassa-sugli-extraprofitti-delle-banche-lo-stato-non-ha-incassato-un-euro/>. Fatto del 2023, citato come precedente.]

# 4.3 Limiti dello studio

- **Anno non concluso.** Molti indicatori coprono periodi parziali, che possono non rappresentare l'intero 2026.
- **Natura dei dati.** Alcune grandezze sono misure indirette: denunce di infortunio invece di casi riconosciuti, retribuzioni contrattuali invece di retribuzioni effettive, affitti richiesti invece di canoni pagati.
- **Fonti secondarie.** Per una parte dei dati la fonte primaria non era accessibile e si è usata la stampa che la riportava; in alcuni casi le fonti divergono (Appendice B).
- **Selezione degli eventi.** Gli eventi documentati sono stati scelti per la loro rilevanza rispetto alle dimensioni del quadro e non sono rappresentativi in senso statistico.
- **Assenza di analisi causale.** Il rapporto descrive associazioni e coincidenze temporali; non stima effetti causali.
- **Quadro interpretativo.** Le dimensioni derivano da un quadro teorico esplicito. Altri quadri organizzerebbero gli stessi dati in modo diverso; per questo dati, elaborazioni e interpretazioni sono tenuti distinti.
- **Dati mancanti.** Per alcune grandezze rilevanti non esiste ancora un dato 2026 (Appendice A).

::: {.parte numero="5" titolo="Conclusioni"}
Che cosa mostrano i dati del 2026 e che cosa resta da misurare.
:::

Il rapporto ha misurato con dati del 2026 dieci dimensioni del rapporto fra capitale e lavoro in Italia. I risultati più netti riguardano il tempo di lavoro e il denaro: dalla primavera le retribuzioni contrattuali crescono meno dei prezzi, mentre gli utili delle maggiori banche e la raccolta dell'azzardo raggiungono livelli molto elevati. La concentrazione della ricchezza resta stabile; la spesa delle famiglie cresce in valore e diminuisce in volume; l'occupazione femminile resta molto bassa nel Mezzogiorno; una parte delle filiere agricole e della moda si regge su lavoro pagato meno dei minimi contrattuali, nei campi della provincia di Latina circa 5 euro l'ora contro 9.

Lo stesso anno registra interventi normativi, amministrativi e giudiziari che vanno in senso opposto: la presunzione di lavoro subordinato per le piattaforme, il diritto alla riparazione, i provvedimenti del Garante sui dati dei lavoratori, le misure delle autorità della concorrenza sull'accesso alle piattaforme, la condanna di primo grado per la morte di un bracciante. Il quadro normativo appare quindi come un campo conteso, non come un dato fisso.

I dati dell'anno intero saranno disponibili a partire dall'inizio del 2027: la media annua dell'inflazione il 5 gennaio, le retribuzioni contrattuali, gli infortuni e i bilanci delle banche fra gennaio e febbraio, il mercato del lavoro del quarto trimestre a marzo. Le grandezze elencate nell'Appendice A saranno disponibili solo nella seconda metà del 2027. Un aggiornamento del rapporto su quella base permetterà di verificare se le tendenze osservate nei periodi parziali si confermano sull'intero anno.

::: {.parte numero="" titolo="Appendici"}
Dati non ancora disponibili per il 2026, discordanze fra le fonti, elaborazioni degli autori.
:::

# A. Dati non ancora disponibili per il 2026

Per le grandezze seguenti non esiste ancora alcun dato 2026, nemmeno parziale; non sono state usate nell'analisi. Si riporta l'ultimo valore disponibile.

| Grandezza | Ultimo valore disponibile | Anno di riferimento e fonte |
|:----------------------------|:----------------------------------------|:--------------------------------|
| Sfratti | 37.122 provvedimenti, 26.632 dei quali per morosità; 18.292 eseguiti | 2025; Ministero dell'Interno, ottobre 2026^[In Il Fatto Quotidiano, 7 ottobre 2026.] |
| Dimissioni convalidate di genitori con figli sotto i tre anni | 59.770, di cui 40.628 madri; fra le madri il 46,4% indica difficoltà legate ai servizi di cura | 2025; Ispettorato nazionale del lavoro, giugno 2026^[<https://www.ispettorato.gov.it/files/2026/06/RELAZIONE-CONVALIDE-2025-11-giugno-2026-.pdf>.] |
| Spesa sanitaria pagata direttamente dalle famiglie | 42,4 mld €, il 22,3% del totale, 719 € a persona; rinuncia a cure necessarie: 9,6% | 2025; Istat, luglio 2026^[<https://www.istat.it/wp-content/uploads/2026/07/Istat-Audizione-Commissione-Affari-Sociali_07-luglio-2026.pdf>.] |
| Lavoro familiare non retribuito | donne 4 h 21 min al giorno, uomini 1 h 54 min | 2023; Istat, settembre 2026^[<https://www.istat.it/comunicato-stampa/tempi-di-lavoro-e-disuguaglianze-di-genere-in-italia-anni-2003-2023/>.] |
| Lavoratori domestici regolari | 804.464, quasi nove su dieci donne | 2025; INPS, giugno 2026^[<https://inps.it/it/it/inps-comunica/notizie/dettaglio-news-page.news.2026.06.osservatorio-sui-lavoratori-domestici-i-nuovi-dati.html>.] |
| Pubblicità online | 8,42 mld €, di cui 7,37 alle piattaforme | 2025; AGCOM, 2026^[<https://www.agcom.it/sites/default/files/documenti/osservatorio/AGCOM_Osservatorio%20n.2-2026_0.pdf>.] |
| Morti sul lavoro nell'intero anno | 1.198 | 2025; INAIL, settembre 2026^[In Euronews, 22 settembre 2026: <https://it.euronews.com/2026/09/22/in-lieve-calo-le-morti-sul-lavoro-in-italia-nel-2025-ma-aumentano-le-denunce-di-infortuni>.] |
| Quota delle azioni e partecipazioni delle famiglie posseduta dal 10% più ricco | oltre il 95% | 2022; Banca d'Italia, 2024 |
| Evasione fiscale e contributiva | oltre 100 mld € l'anno | 2022; Ministero dell'Economia, 2026 |

Table: Grandezze senza dati 2026 e ultimo valore disponibile.

# B. Discordanze fra le fonti

- **Azzardo, primi nove mesi.** Il dato del Ministero dell'Economia riportato dalla stampa indica una crescita della raccolta del 24% senza specificare il periodo di confronto; per la variazione si usa il dato del primo trimestre dell'Agenzia delle dogane e dei monopoli (+17%).
- **Legge di bilancio per il 2027.** Nel testo del governo il prelievo sui giochi è di 720 milioni secondo Il Post e di 952 secondo ItaliaOggi; quello su banche e assicurazioni di 5 miliardi secondo Il Post e fra 5,5 e 6 secondo Il Sole 24 Ore. Per il testo poi diventato legge Equita stima circa 550 milioni in più nel 2027, MF Milano Finanza 6 miliardi in tutto. Per energia e difesa Il Post indica 14,4 miliardi nel primo testo e 8,2 nella legge.
- **Utili bancari.** Oltre 22,5 miliardi per le prime cinque banche secondo First Cisl; 23,2 miliardi per le prime sei secondo Value Partners. I perimetri sono diversi.
- **Posti nei nidi.** I 150.000 posti dichiarati dal governo comprendono nidi e scuole dell'infanzia e posti in strutture ricostruite; i 63.500 posti calcolati dall'Osservatorio sui conti pubblici italiani sono l'aumento netto dei soli posti di nido rispetto al 2021.
- **Affitti.** Le serie trimestrali di idealista pubblicate nel corso del 2026 non sono del tutto coerenti fra loro; si usano solo i valori del terzo trimestre.
- **Cooperativa GFF.** Per il primo anno le fonti indicano 24 o 25 posti di lavoro.
- **Rendimento dei conti correnti.** L'ABI indica per ottobre un tasso medio dello 0,40% sui conti correnti; la Banca d'Italia indica per agosto lo 0,20% sui conti correnti delle sole famiglie. Nel testo e nella figura 7 si usa il primo, più prudente (Appendice C).
- **Inflazione di fondo.** A novembre la componente di fondo cresce dell'1,7% su un anno; la media acquisita per il 2026 è dell'1,8%. Sono due misure diverse.

# C. Elaborazioni

| Elaborazione | Calcolo | Risultato |
|:----------------------------------------------|:------------------------------------------|:--------------|
| Quota della ricchezza del 40% centrale | 100 − 60,4 − 7,3 | 32,3% |
| Quota dei dipendenti sugli occupati, ottobre | 19,048 / 24,314 milioni | 78,3% |
| IPCA medio del primo trimestre | (1,0 + 1,5 + 1,6) / 3 | 1,4% |
| Rapporto fra TAEG del credito al consumo e tasso dei conti correnti | 10,8 / 0,40 (ABI, ottobre); 10,78 / 0,20 (famiglie, Banca d'Italia, agosto) | circa 27; circa 54 |
| Quota della perdita dei giocatori non incassata dallo Stato, primo trimestre | 5,71 − 2,68 | 3,03 mld € |
| Canone mensile per 60 m² | affitto al m² × 60: Milano 22,4; Firenze 21,7; Italia 14,6; Torino 13,5 | 1.344; 1.302; 876; 810 € |
| Copertura dei nidi nel 2019 | 37 − 9 punti | 28 posti ogni 100 bambini |
| Alloggi popolari vuoti rispetto alle famiglie in graduatoria | 61.300 / oltre 650.000 | meno di un decimo |
| Variazione import moda, gennaio-agosto | 28.969 / 28.881 − 1 | +0,3% |

Table: Elaborazioni degli autori sui dati delle fonti.

```{=latex}
\clearpage
\thispagestyle{empty}
\vspace*{\fill}
\begin{center}
\includegraphics[width=3cm]{fig/simbolo.png}\par\vspace{10pt}
{\lexmedium\small\color{terrascura}La rivoluzione silenziosa \textbullet{} Bilancio 2026}\par\vspace{4pt}
{\footnotesize\color{grigio}Dati riferiti al 2026, con il periodo indicato per ogni valore}
\end{center}
\vspace*{\fill}
```
