# P-H17 · Inercia-menetrendek a PSO-ban – rövid jelentés

**Név:** Örmény Gergely · **Feladat:** P-H17 (Haladó, egyéni) · **Seed-lista:** 42–71 (30 db, minden változatnál ugyanaz)
**Notebook:** `PH17_Inercia_menetrendek.ipynb` (a „Futtatás mind” után hibátlanul lefut, kb. 20 másodperc)

## 1. Feladat
Egy baktériumtenyészet logisztikus növekedési modelljének, N(t) = K / (1 + (K − N₀)/N₀ · e^(−rt)), három paraméterét (r, K, N₀) illesztettük részecskeraj-optimalizálással (PSO) 21 zajos mérési pontra (valódi értékek: r = 0,8; K = 100; N₀ = 5; 3% zaj). A költség a négyzetes hibák összege (SSE). Az adatok és a költségfüggvény a tanári Colab-csonkból származnak, változtatás nélkül.

A kérdés: hogyan befolyásolja az **inercia-menetrend** a PSO pontosságát és konvergencia-sebességét?

## 2. Módszer
| Változat | Frissítés | Paraméterek |
|---|---|---|
| Konstans w | v ← w·v + c₁r₁(p − x) + c₂r₂(g − x) | w = 0,6; c₁ = c₂ = 1,7 (Trelea, 2003) |
| Lineárisan csökkenő w | ugyanaz, w(t) = 0,9 − 0,5·t/(T − 1) | c₁ = c₂ = 2,0 (Shi és Eberhart, 1998/1999) |
| χ (Clerc) | v ← χ·(v + φ₁r₁(p − x) + φ₂r₂(g − x)) | φ₁ = φ₂ = 2,05; χ ≈ 0,7298 (Clerc és Kennedy, 2002) |

Közös beállítások: 30 részecske, 500 iteráció, vagyis **15 030 kiértékelés futásonként**; Vmax = 0,2·(HI − LO); a falnál vágás és v = 0; 30 független futás változatonként, azonos seedekkel (párosított kísérlet). Referencia-optimum (F_REF = 72,0338): `scipy.optimize.curve_fit`. Alapvonal: véletlen keresés azonos költségvetéssel. Abláció: futás Vmax nélkül.

A kód helyességét 8 automatikus teszt ellenőrzi (tartományon belül maradás, a pBest másolat és nem hivatkozás, a görbe monotonitása, reprodukálhatóság, a χ értéke stb.).

## 3. Eredmények
| | konstans w | lineárisan csökkenő w | χ (Clerc) |
|---|---|---|---|
| sikeres futás (F ≤ F_REF·(1 + 10⁻⁶)) | 30/30 | 30/30 | 30/30 |
| becsült r / K / N₀ (minden futásban) | 0,8297 / 97,79 / 4,719 | ugyanaz | ugyanaz |
| legnagyobb paraméterhiba a valódihoz képest | 5,61% (N₀) | 5,61% (N₀) | 5,61% (N₀) |
| kiértékelés az 1%-os célig, medián (IQR) | **780** (233) | 3900 (870) | 960 (270) |
| kiértékelés a 10⁻⁶ célig, medián (IQR) | **1965** (300) | 7920 (638) | 2715 (428) |
| 10⁻⁶ célig Vmax nélkül, medián | 2055 | 8160 | 2895 |

- **Statisztika (10⁻⁶ cél):** Friedman-teszt χ² = 60,0, p ≈ 9·10⁻¹⁴; páronkénti Wilcoxon-teszt Holm-korrekcióval: mindhárom pár különbsége szignifikáns (p ≈ 5·10⁻⁶).
- **Alapvonal:** a véletlen keresés mediánja F = 162,4, legjobbja 86,5. A legrosszabb PSO-futás (72,034) is jobb a legjobb véletlen keresésnél.

Ábrák (az `abrak/` mappában): `illesztes.png`, `tanulasi_gorbek.png`, `tanulasi_gorbek_eleje.png`, `boxplot_sebesseg.png`, `boxplot_parameterhibak.png`, `diverzitas.png`, `menetrendek.png`. Nyers adatok: `eredmenyek/*.csv`.

## 4. Elvárt–kapott
| Elvárt | Kapott | Teljesül-e | Magyarázat |
|---|---|---|---|
| Mindhárom változatnál r, K, N₀ a ±10%-on belül | legnagyobb hiba 5,61% (N₀), mindhárom változatnál, mind a 30 futásban | igen | a maradék hiba a 3%-os zajból ered: a PSO pontosan a legkisebb négyzetes optimumot találja meg (ugyanazt, mint a `curve_fit`) |
| A konvergencia sebessége eltér (ábra) | medián 1965 / 7920 / 2715 kiértékelés a 10⁻⁶ célig; Friedman p ≈ 9·10⁻¹⁴ | igen | a lineáris menetrend sokáig nagy inerciával „felfedez”, ezért lassú; a konstans w = 0,6 a leggyorsabb |

## 5. Értelmezés
1. Ezen az egymóduszú, háromparaméteres feladaton **mindhárom menetrend megbízhatóan megtalálja az optimumot**. Az inercia-menetrend nem a végeredményt, hanem a **sebességet** befolyásolja.
2. A **lineárisan csökkenő w** kb. 3–5-ször lassabb. A diverzitás-ábra mutatja az okát: a raj a futás nagy részében szétszórt marad, és csak akkor kezd finomhangolni, amikor w már kicsi. Mivel a menetrend az iterációszámhoz (500) van kötve, a lassúság a költségvetés függvénye, és egy multimodális feladaton ez a hosszabb felfedezés előny is lehetne.
3. A **konstans w = 0,6** még a χ-nél is gyorsabb, mert kisebb az inerciája, így gyorsabban csökken a diverzitás. Egymóduszú tájon ez előny, megtévesztő tájon viszont korai beragadáshoz vezethetne.
4. **Abláció:** Vmax nélkül mindhárom változat stabil marad, és csak néhány százalékkal lassul, ezért ezen a feladaton a sebességkorlát nem döntő tényező.
5. **Következő lépés:** ugyanez a három menetrend egy multimodális feladaton (pl. 10D Rastrigin) és több zajszinten; a lineáris menetrend hosszának hangolása a költségvetéstől függetlenül.

## Források
- Shi, Y., Eberhart, R. (1998): A modified particle swarm optimizer. *IEEE ICEC*, 69–73.
- Shi, Y., Eberhart, R. (1999): Empirical study of particle swarm optimization. *IEEE CEC*, 1945–1950.
- Clerc, M., Kennedy, J. (2002): The particle swarm – explosion, stability, and convergence in a multidimensional complex space. *IEEE Trans. Evol. Comput.* 6(1), 58–73.
- Trelea, I. C. (2003): The particle swarm optimization algorithm: convergence analysis and parameter selection. *Information Processing Letters* 85(6), 317–325.
- SAPIENTIA EMTE, Bioinformatika kurzus gyakorlótere: a P-H17 Colab-csonkja és a PSO-modul.
