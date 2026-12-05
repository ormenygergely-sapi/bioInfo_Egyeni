# P-H17 · Inercia-menetrendek (PSO) – egyéni projekt

Örmény Gergely · SAPIENTIA EMTE, BIGYO – Bioinformatika. Egy logisztikus növekedési modell (r, K, N₀) illesztése részecskeraj-optimalizálással, három inercia-menetrend összevetése: **konstans w**, **lineárisan csökkenő w** és **Clerc-féle χ (konstrikció)**.

## Tartalom
| Fájl / mappa | Mi ez? |
|---|---|
| `PH17_Inercia_menetrendek.ipynb` | a teljes megoldás: implementáció, tesztek, kísérletek, ábrák, statisztika, elvárt–kapott táblázat (lefuttatva, kimenetekkel) |
| `jelentes.md` | rövid jelentés (eredmények, értelmezés, források) |
| `abrak/` | a notebook által mentett ábrák |
| `eredmenyek/` | nyers eredmények CSV-ben (futásonként, összesítő, statisztika, abláció, elvárt–kapott) |
| `requirements.txt` | a szükséges csomagok |
| `setup_and_run.bat` | Windows-os telepítő és indító |

## Futtatás
**Windows:** kattints duplán a `setup_and_run.bat` fájlra. Ha kell, telepíti a Pythont, létrehoz egy virtuális környezetet (`.venv`), feltelepíti a csomagokat, és megnyitja a notebookot a Jupyterben. Másodszorra már csak elindítja.

**Google Colab:** töltsd fel a notebookot, majd *Futtatás → Az összes futtatása*. Semmit nem kell telepíteni.

**Kézzel:**
```
pip install -r requirements.txt
jupyter notebook PH17_Inercia_menetrendek.ipynb
```
A teljes futás kb. 20 másodperc. A seed rögzített (42–71), ezért minden futtatás ugyanazt az eredményt adja.

## Fő eredmény röviden
Mindhárom menetrend mind a 30 futásban megtalálja a legkisebb négyzetes optimumot (r ≈ 0,830; K ≈ 97,79; N₀ ≈ 4,72; mind a valódi érték ±10%-án belül). A különbség a sebességben van: a 10⁻⁶ pontosságig szükséges kiértékelések mediánja **1965** (konstans w = 0,6), **2715** (χ) és **7920** (lineárisan csökkenő w); a Friedman-teszt szerint p ≈ 9·10⁻¹⁴.
