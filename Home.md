# Memote - A continuously integrated _me_tabolic _mo_del _te_sting suite

**DISCLAIMER: This page is currently under construction. **

We're hard at work to make memote the most comprehensive functional testing pipeline for genome-scale metabolic models.

## Test Catalogue
Overview of the status of tests that memote runs

**core**
1. basic
- [X] Test presence model ID
- [x] Test presence genes
- [x] Test presence reactions
- [ ] Test presence GPR
- [x] Test presence metabolites
- [X] Test presence metabolite cormula
- [ ] Test presence metabolite charge
2. biomass
- [X] Test presence biomass reaction(s)
- [X] Test biomass consistency (sum = 1 g/mmol/h)
- [X] Test biomass production (growth rate) in default state of the model
- [X] Test biomass precursor production in default state of the model
- [X] Test biomass precursor production in open state of the model
3. consistency
- [X] Test stoichiometric consistency
- [X] Test ATP production in closed state of the model
- [X] Test unbalanced reactions
- [X] Test blocked reactions
- [ ] Test cycle reactions
4. annotation
- [X] Test consistency of metabolite IDs (belonging to a known database namespace)
- [X] Test presence metabolite annotations
- [X] Test presence of specific type of metabolite annotations in MIRIAM style
    - [X] Kegg
    - [X] Seed
    - [X] InchI
    - [X] Chebi
    - [X] HMDB
    - [X] Reactome
    - [X] MetaNetX
    - [X] BiGG
    - [X] Biocyc
- [X] Test validity of metabolite annotation identifiers
- [X] Test consistency of reaction IDs (belonging to a known database namespace)
- [X] Test presence reaction annotations
- [X] Test presence of specific type of reaction annotations in MIRIAM style
    - [X] Rhea
    - [X] Kegg
    - [X] MetaNetX
    - [X] BiGG
    - [X] EC-Code
    - [X] BRENDA
    - [X] Biocyc
- [X] Test validity of reaction annotation identifiers
- [X] Test consistency of gene IDs (belonging to refseq/ genbank namespace of target organism)
- [ ] Test presence gene annotations
- [ ] Test presence of specific type of gene annotations in MIRIAM style
    - [ ] RefSeq gene ID
    - [ ] Genbank gene ID
    - [ ] Uniprot
    - [ ] Swissprot
    - [ ] EC-Code
    - [ ] BRENDA
    - [ ] E.Coli Gene Names
- [ ] Test validity of gene annotation identifiers
5. syntax
    1. BiGG specific:
        - [X] Test if non-transport reactions tagged to be in a compartment act on metabolites from that compartment
        - [X] Test if non-transport reactions outside the cytosol are tagged accordingly
        - [X] Test that non-abc transport reactions are tagged with 't'
        - [X] Test that abc transport reactions are tagged with 'abc'
        - [X] Test that metabolite IDs are all lower-case within exceptions
        - [ ] Test that reaction IDs are all upper-case within exceptions
        - [X] Test that demand reaction IDs are all prefixed with 'DM_'
        - [X] Test that exchange reaction IDs are all prefixed with 'EX_'
        - [X] Test that sink reaction IDs are all prefixed with 'SK_'
**data**
1. basic
- [ ] Test if input data is present
- [ ] Test that input data is in the specified format
2. genome
- [ ] Test if gene essentiality data is available
- [ ] Test if predictions equal gene essentiality results
3. media
4. secprod