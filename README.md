<picture>
  <source media="(max-width: 600px) and (prefers-color-scheme: dark)" srcset="./assets/layth-mobile-dark.svg">
  <source media="(prefers-color-scheme: dark)" srcset="./assets/layth-dark.svg">
  <source media="(max-width: 600px)" srcset="./assets/layth-mobile.svg">
  <img src="./assets/layth.svg" width="100%" alt="Layth Qassem, PharmD, MS. Clinical research software.">
</picture>

I build tools for clinical research. When a model gets 17 of 20 predictions right, I want to see the three it missed.

## Antibiotic resistance

[Genomic Resistance Mapping](https://github.com/editnori/Genomic-Resistance-Mapping-GRM-) uses bacterial DNA to predict how a lab will classify a sample for a particular antibiotic. The 20 practice samples split into two groups. The lab found 2 resistant and 18 susceptible.

<a href="https://genomicresistance.com/#count">
  <picture>
    <source media="(max-width: 600px) and (prefers-color-scheme: dark)" srcset="./assets/practice-mobile-dark.svg">
    <source media="(prefers-color-scheme: dark)" srcset="./assets/practice-dark.svg">
    <source media="(max-width: 600px)" srcset="./assets/practice-mobile.svg">
    <img src="./assets/practice.svg" width="100%" alt="In the practice set the model got 0 of 2 resistant samples and 17 of 18 susceptible samples right.">
  </picture>
</a>

The model missed **both resistant samples**. One susceptible sample triggered a false alarm. [Give the two groups equal weight](https://genomicresistance.com/#balance) and try `Fix one miss` and `Fix the false alarm`. Which moves the score more?

---

[**metaproof**](https://github.com/editnori/metaproof) combines results from clinical trials. In the [synthetic blood pressure example](https://github.com/editnori/metaproof/tree/main/examples/nicotinamide-riboside/out_SYNTHETIC/SYNTHETIC_sbp), you can see how much each trial contributes and what happens to the estimate when you leave that trial out.

In the [**cTAKES USDHUB demo**](https://ctakesusd.dev/clinical-basics/#rows), select `fever` in `No fever`. The matching row shows `NEG` under polarity.

For fun, I made a [fast-forward speed menu for the Game Boy Color core on **Analogue Pocket**](https://github.com/editnori/analogue-pocket-fastforward-guide). Try `1.5x` under `Speed Level` when double speed feels a little too fast.
