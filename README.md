# Effects from Institutions on the Adoption of Green Technology: Why Nations Fail to Address the Climate Crisis

My final term paper for **ECON 339** at the University of British Columbia (November 2021), along with the Jupyter notebook I used for the cross-country analysis.

📄 **Paper:** [`Final Paper - ECON339 - Eli Carlin-Coleman.pdf`](Final%20Paper%20-%20ECON339%20-%20Eli%20Carlin-Coleman.pdf)
📓 **Analysis:** [`Data analysis.ipynb`](Data%20analysis.ipynb)

---

## Summary of the paper

At COP26, national commitments could at best limit warming to 1.8°C, short of the 1.5°C goal. In this paper I ask how **national institutions** help or hinder the adoption of green technology. I extend the institutional framework of Acemoglu et al. (2005) to argue that the switch from non-renewable to renewable energy is incentivised by **inclusive institutions**, and I test the idea with cross-country data.

**Argument**

- **Framework.** Following Acemoglu et al. (2005), political institutions and the distribution of resources determine *de jure* and *de facto* political power. That power shapes economic institutions, which in turn determine economic performance and the next period's distribution of resources. The loop makes institutions self-reinforcing. **Extractive** institutions let a narrow group take a bigger share of the "pie"; **inclusive** institutions force groups to compromise and grow it instead.
- **Political institutions.** Cirone & Urpelainen (2013) argue that very diverse coalitions struggle to agree on how to share the costs of the energy transition. I accept this, but propose a competing effect: the poor and marginalised face the greatest climate risk (Sarun et al., 2018) and are the groups most often excluded from power, so adoption should keep rising until they are included in the coalition.
- **Economic institutions.** Acemoglu et al. (2017) suggest that "cutthroat" capitalism with strong property rights drives innovation better than "cuddly", equitable capitalism. I argue this does not hold up: US innovation relied heavily on public research (Chernomas & Hudson, 2019), strong property rights can slow collective invention (Allen, 1983), and patents are a poor proxy for real innovation (Keyhani et al., 2010). Because clean-energy research has large positive externalities, only inclusive economic institutions give adequate incentives.
- **A new mechanism.** Extractive industries suit extractive institutions: resource extraction is easy to monopolise, earns high rents, and often needs land taken by force. Renewable energy relies on abundant resources with near-zero marginal cost, so there are few rents to capture. I therefore predict that **democratic strength is positively associated with renewable adoption, while inequality and monopoly (proxied by resource rents) are negatively associated.**

```mermaid
flowchart LR
    A["Inclusive political institutions<br/>(democratic strength)"] --> C["Broad de jure &<br/>de facto power"]
    B["Equitable distribution<br/>of resources<br/>(low inequality)"] --> C
    C --> D["Economic institutions that favour<br/>clean energy: no fossil subsidies,<br/>research funding, and a carbon tax"]
    D --> E["Renewable energy adoption"]
    E --> F["Growth of the economic 'pie'<br/>with low rents to capture"]
    F -. "feedback" .-> B
    M["Extractive industries<br/>(high resource rents)"] -- "concentrate power,<br/>block the transition" --> C
```

*The proposed mechanism, written in the language of Acemoglu et al.'s framework (my summary of the paper's argument).*

**Evidence and method**

- **Outcome:** the change in primary energy supply between 2015 and 2019, separately for *renewables* (solar, wind, geothermal, biofuels, hydro, and nuclear) and *non-renewables* (coal, peat, oil shale, crude oil, and NGL). Non-renewables act as a comparison: an effect that appears for both is about energy supply in general, not about clean energy.
- **Institutional measures:** the V-Dem electoral democracy index (democratic strength), the Palma ratio (inequality), natural resource rents (a proxy for monopolisation), and The Heritage Foundation's property rights ranking. No usable measure of coalition homogeneity was found.
- **Model:** all variables are min-max normalised and an OLS regression is fit for each outcome.

**Findings**

![Regression coefficients for renewables and non-renewables](images/regression_coefficients.png)

- **Some support for the hypothesis.** Stronger property rights, greater inequality, and weaker democratic institutions are associated with a larger increase in **non-renewable** supply. Lower resource rents are associated with a larger increase in **renewables**. Both results fit the claim that extractive institutions go with fossil fuels and inclusive institutions with clean energy. The results also do not support the claim that strong property rights are needed for new technology.
- **But the two models look alike.** Every coefficient has the same sign for renewables and non-renewables. The stronger finding is about energy supply in general: property rights and inequality go with more new supply, while high resource rents and strong democracy go with less. Less developed countries may simply need to spend more of their GDP on new supply, or efficient markets may be better at building it. I leave this to future research.
- **The fit is weak.** The models explain little of the variation (R² = 0.04 for renewables and 0.07 for non-renewables, from the notebook's output), consistent with non-institutional factors such as demographics, path dependency, and resource endowments also being at play.

**Conclusion.** The paper finds some support for the idea that inclusive institutions are associated with clean-energy adoption, but cannot say definitively that institutions matter. Above all it shows a gap in current research. More precise indicators of institutional strength and more disaggregated, local data could close it.

---

## What the notebook does

1. **Load the data.** It reads the Euromonitor/IEA energy-supply exports, the property rights and resource rents rankings, WIID, and V-Dem from [`Datasets/`](Datasets).
2. **Clean it.** For each energy source it keeps the 2015 and 2019 values per country and treats missing entries (`-`) as 0. Nuclear supply is converted from kWh to tonnes of oil equivalent so it can be added to the other sources. Country names are harmonised (for example, `USA` → `United States`).
3. **Aggregate.** It sums renewables and non-renewables by country and takes the 2015 to 2019 change in each.
4. **Model.** It joins each outcome to the four institutional measures, min-max normalises everything, runs a 4-component PCA, and fits an OLS regression with scikit-learn, reporting coefficients and R².

The chart above is re-plotted from the coefficients saved in the notebook's output by [`images/plot_coefficients.py`](images/plot_coefficients.py).

> [!NOTE]
> **Known issues.** The notebook is left as it was when I submitted the paper, and it does not run from top to bottom:
>
> - It uses `oecd_processed`, `gdp_processed`, `palma_processed`, `democracy_processed`, and `labels`, but never defines them, and the line building `palma_country_list` is unfinished. `Palma.xls` is never loaded. The saved outputs come from an earlier state of the session.
> - Table 1 of the paper says the change in energy supply is **divided by GDP**. The committed code does not divide by GDP, so I can't confirm from the notebook alone that the regressions in Table 2 used the GDP-normalised outcome.

---

## Repository layout

```
.
├── Datasets/                   # Raw inputs: Euromonitor/IEA energy supply, rankings, WIID, and V-Dem
├── images/                     # README figure and the script that draws it
├── Data analysis.ipynb         # Data processing, PCA, and regressions
└── Final Paper - ECON339 - ….pdf
```

## Running the notebook

Requires Python with `pandas`, `numpy`, `scikit-learn`, and Jupyter, plus `xlrd` (for the `.xls` files) and `openpyxl` (for `WIID.xlsx`):

```bash
pip install pandas numpy scikit-learn xlrd openpyxl jupyter
jupyter notebook "Data analysis.ipynb"
```

Run it from the repository root, because the data is loaded through relative paths under `./Datasets/`. See the known issues above before you expect it to run cleanly. To redraw the README figure, run `pip install matplotlib` and then `python images/plot_coefficients.py`.

## Data sources

- International Energy Agency, *Primary Energy Supply*, by source (total; solar, wind, and other; coal, peat, and oil shale; crude oil and NGL; geothermal; biofuels and waste; hydro; nuclear), via Euromonitor International
- The Heritage Foundation, *Property Rights Ranking*, via Euromonitor International
- World Bank, *Natural Resources Rents*, via Euromonitor International
- UNU-WIDER (2021), *World Income Inequality Database (WIID) Companion dataset*
- Coppedge & Gerring (2021), *V-Dem Country-Year Dataset v11.1*

The full reference list is in the paper.
