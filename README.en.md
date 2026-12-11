# The Vagus Nerve — Cholinergic Anti-Inflammatory Pathway (CAP) and the Inflammatory Reflex

- Date / 日期: 2026-12-11 14:17 (Asia/Shanghai)
- Field / 学科: Physiology or Medicine（Physiology or Medicine Prize track / 生理学或医学奖轨道）
- Status / 状态: Open — formal statement, NOT proved（形式化表述，未证明）

> Honesty boundary: This repository records a topic survey for a "candidate for a possible future Nobel Prize." "Candidate" is a topic judgment based on public heat and influence; it **is not a prize prediction and does not represent original research**. The cloud runtime has no Lean toolchain or Mathlib cache, so `lake build` is not guaranteed to pass; the `sorry` in `Topic.lean` does not represent a completed proof.

## Background

Inflammation was long viewed as a local immune response to infection and injury, while the nervous system was seen mainly as the control system for autonomic functions such as heart rate and gut motility. Around the 1990s, researchers found that pro-inflammatory cytokines (e.g., IL-1β) can transmit inflammatory signals to the central nervous system through vagal afferents, suggesting a bidirectional neuro-immune loop termed the **inflammatory reflex**.

In a rat endotoxin (LPS) shock model, Kevin J. Tracey's group found that electrical stimulation of the efferent vagus nerve markedly suppresses the rise of circulating tumor necrosis factor (TNF) and improves lethal endotoxemia. Borovikova et al. published "Vagus nerve stimulation attenuates the systemic inflammatory response to endotoxin" (Nature, 2000, 405, 458–462), naming this efferent-nerve suppression of cytokines the **cholinergic anti-inflammatory pathway (CAP)**. The framework established the autonomic nervous system as a physiological negative-feedback regulator of inflammation and spawned the non-pharmacological, neuromodulatory anti-inflammatory paradigm of **bioelectronic medicine**. This direction **has not yet received the Nobel Prize in Physiology or Medicine**.

## Mechanism and Key Experimental Evidence

- **Efferent vagus — spleen — macrophage axis**: Preganglionic fibers from the dorsal motor nucleus of the vagus synapse in the celiac–superior mesenteric plexus; postganglionic catecholaminergic fibers project in the splenic nerve. Acetylcholine-synthesizing T cells relay acetylcholine in the spleen, acting on the alpha7 nicotinic acetylcholine receptor (alpha7nAChR) on red-pulp and marginal-zone macrophages to suppress release of TNF, IL-1β, IL-6 and IL-18, while sparing the anti-inflammatory cytokine IL-10 (Borovikova et al., Nature 2000).
- **Receptor requirement**: Wang et al. (2003) used alpha7nAChR knockout mice to show the receptor is required for vagal inhibition of LPS-induced TNF; knockout mice had significantly higher serum, splenic and hepatic TNF than wild type, indicating tonic CAP inhibition during endotoxemia.
- **Splenic nerve and relay cells**: Rosas-Ballina et al. (PNAS, 2008, 105, 11008–11013) showed the splenic nerve is a two-neuron serial chain (preganglionic vagal + postganglionic sympathetic); splenic-nerve transection or catecholamine depletion abolishes the anti-inflammatory effect of VNS. Rosas-Ballina et al. (Science, 2011, 334, 98–101) further identified acetylcholine-synthesizing T cells relaying neural signals in the vagus–spleen circuit. Huston et al. (J. Exp. Med., 2006, 203, 1623–1628) showed splenectomy inactivates CAP in lethal endotoxemia and polymicrobial sepsis.
- **Central integration and parameter separation**: Central muscarinic networks require an intact vagus for regulation (Pavlov et al., PNAS, 2006, 103, 5219–5223); the VNS voltage/frequency used to suppress TNF lies below the threshold for reducing heart rate, showing immune control and cardiac control are separable in parameter space.

## Neuromodulation Engineering (Devices and Parameters)

- **Implanted vagus nerve stimulation (VNS)**: A bipolar electrode wrapped around the cervical vagus trunk delivers low-frequency (typically a few Hz) short pulses from an implanted pulse generator; originally used for refractory epilepsy and depression, later explored for safety and dosing in inflammatory/autoimmune disease.
- **Non-invasive and targeted stimulation**: Transcutaneous/transauricular vagal stimulation (taVNS, stimulating the auricular vagal branch), local splenic-nerve or organ-targeted stimulation, and pulsed ultrasound are under study as non-invasive activators.
- **Pharmacological surrogate**: Selective alpha7nAChR agonists (e.g., GTS-21/DMXB-A) can mimic CAP cytokine suppression in vitro and in animal models.
- **Verifiable endpoints**: Serum/tissue TNF, IL-1β and IL-6 levels; loss of effect after alpha7nAChR knockout or splenectomy; separation of stimulation parameters from cardiac/respiratory side effects.

## Applications

- **Autoimmune and inflammatory disease**: In models of rheumatoid arthritis, inflammatory bowel disease, sepsis, ischemia–reperfusion injury and pancreatitis, VNS or alpha7 agonists reduce cytokine-mediated injury; implanted VNS for rheumatoid arthritis has entered early human safety pilot studies.
- **Bioelectronic medicine**: Local, closed-loop, on-demand neural electrical stimulation to replace or reduce systemic immunosuppressive drugs, lowering the infection and metabolic side effects of long-term medication.
- **Neuro-immune cross-disciplinary research**: A mechanistic framework for the brain–spleen–immune axis and the feedback of inflammation on the CNS (fever, anorexia, sickness behavior).

## Open Problem

This is a neuroimmunology topic; the core open problem can be stated as:

> Can the complete cell-type and molecular circuit of the inflammatory reflex — vagal afferent → central integration → efferent vagus → splenic nerve → ACh relay → alpha7nAChR macrophage — be fully resolved, and can safe, quantifiable neuromodulation (or alpha7 agonism) parameters reproducibly lower the pro-inflammatory cytokine burden and clinical activity of specific inflammatory diseases in controlled human trials, advancing "physiological neural anti-inflammation" from animal models to a standardized, verifiable therapy?

This problem sits at the intersection of neuroimmune mechanism and clinical translation; this repository provides no proof and marks the open goal only with the placeholder `sorry` in `Topic.lean`.

## Expected Contribution

- Organize the efferent-vagus–spleen–alpha7nAChR macrophage mechanism of CAP since the 2000 Borovikova/Tracey Nature paper, together with the key genetic and surgical-lesion evidence.
- Record the discoveries of the two-neuron splenic-nerve chain and the ACh-synthesizing T-cell relay, as well as the device and pharmacological implementation paths of bioelectronic medicine.
- Clarify the conceptual boundary between CAP (efferent vagal anti-inflammation) and vagal-afferent fever/anorexia, the classical sympathetic–adrenal medulla stress response, immune checkpoint therapy (2018 Nobel Prize) and optogenetics (2026 Nobel Prize).

## Limitations and Risks

- Circuit details (the intrasplenic source of ACh, the generality of the T-cell relay, and species/model differences) remain debated, and some mechanistic claims have been questioned or revised on replication.
- Human evidence consists mostly of small early safety pilots without large randomized controlled efficacy endpoints; long-term implant side effects, optimal parameters and beneficiary populations are unsettled.
- Extrapolation from rat endotoxemia to chronic human autoimmune disease carries uncertainty.
- Whether this direction will be nominated or awarded the Nobel Prize in Physiology or Medicine cannot be verified (nominations are secret); this repository makes no prize prediction, and its major-prize backing (Citation Laureates/Lasker/Breakthrough) is currently limited.
- This repository is an open-problem stub; the cloud has no Lean toolchain or Mathlib, and `candidateStatement` is a placeholder, not a formalized theorem.

## References

1. Borovikova L.V., Ivanova S., Zhang M., Yang H., Botchkina G.I., Eaton J.W., Tracey K.J., "Vagus nerve stimulation attenuates the systemic inflammatory response to endotoxin", Nature 405, 458–462 (2000) (cited in Pavlov & Tracey, Nat. Neurosci. 2017): https://www.nature.com/articles/nn.4477
2. Rosas-Ballina M. et al., "Splenic nerve is required for cholinergic antiinflammatory pathway control of TNF in endotoxemia", PNAS 105, 11008–11013 (2008) (full text, PMC): https://pmc.ncbi.nlm.nih.gov/articles/PMC2504833/pdf/zpq11008.pdf
3. Rosas-Ballina M., Olofsson P.S., Ochani M., …, Tracey K.J., "Acetylcholine-Synthesizing T Cells Relay Neural Signals in a Vagus Nerve Circuit", Science 334, 98–101 (2011): https://www.science.org/doi/10.1126/science.1209985
4. Huston J.M. et al., "Splenectomy inactivates the cholinergic antiinflammatory pathway during lethal endotoxemia and polymicrobial sepsis", J. Exp. Med. 203, 1623–1628 (2006) (cited in Nat. Rev. Neurosci. 2021 review): https://www.nature.com/articles/s41583-021-00555-4
5. Pavlov V.A., Tracey K.J., "Neural regulation of immunity: molecular mechanisms and clinical translation", Nature Neuroscience 20, 184–194 (2017) (review of CAP mechanism and bioelectronic-medicine clinical progress): https://www.nature.com/articles/nn.4477
6. Official announcement of the 2026 Nobel Prize in Physiology or Medicine (Deisseroth / Hegemann / Nagel, optogenetics; avoidance reference): https://www.nobelprize.org/prizes/medicine/2026/press-release/

## Repository Structure

```
.
├── README.md        # Chinese abstract (this file's counterpart)
├── README.en.md     # English abstract, section-aligned with the Chinese
├── Topic.lean       # Lean 4 open-problem stub (sorry = uncompleted open goal)
├── lakefile.toml    # Lake config; lean_lib named NobelDaily
├── lean-toolchain   # leanprover/lean4:v4.37.0-rc1
├── .gitignore       # ignores /.lake, *.olean, *.ilean, lake-manifest.json
└── CHANGELOG.md     # 0.1.0 initial entry (bilingual)
```

## License

This repository is released under the Apache-2.0 License; content is a compilation of public material and does not represent the position of any institution.
