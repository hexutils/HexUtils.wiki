# Reweighting of simulated events

## MELA

Either using saved elements from JHUGen or interfacing MELA with HexUtils... etc

## Alternate hypotheses (primary Higgs production modes)

Reference to anomalous couplings in H → ZZ vertex [More to come]

### Gluon fusion

[Dictionary of branches/couplings]

### Electroweak production

[Dictionary of branches/couplings]

# Weights used to estimate yield

## Theory-level

xsec, lumi, k-factors, etc

KFactor_QCD_ggZZ_Nominal

KFactor_EW_qqZZ, KFactor_QCD_qqZZ_M(?)

LepSF(?)

## Reconstruction

overallEventWeight, L1prefiringWeight, Bin40, etc

overallEventWeight (which is normalized by gen_sumWeights) = PUWeight * genHEPMCweight * dataMCWeight * trigEffWeight

Bin40 = gen_sumWeights = Sum(PUWeight * genHEPMCweight)

## Examples for use in analysis

### Gluon fusion (JHUGen off-shell)

p_Gen_GG_SIG_kappaTopBot_1_ghz1_1_MCFM * KFactor_QCD_ggZZ_Nominal * lumi_year * 1000 * xsec * overallEventWeight * L1prefiringWeight / Bin40

### Electroweak production (JHUGen off-shell)

p_Gen_JJEW_SIG_ghv1_1_MCFM * 0.5 * lumi_year * 1000 * xsec * overallEventWeight * L1prefiringWeight / Bin40

### ZZTo4l qqbar background

KFactor_EW_qqZZ * KFactor_QCD_qqZZ_M * lumi_year * 1000 * xsec * overallEventWeight * L1prefiringWeight / Bin40