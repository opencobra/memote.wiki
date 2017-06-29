Currently, memote only supports data from gene essentiality studies. However, we intend to expand on the types of supported experiments. This article gives a brief introduction to the file and naming requirements.

# Types of Experiments:
For now, we plan to support four principal types of experiments and their corresponding datasets. Each type has an assorted filename prefix, but there is only one file type for all inputs: tab-delimited CSV.

| Type of Experiment  | Examples  | Required Prefix  |
|---|---|---|
| Gene Manipulation  | Essentiality, Knockdown, (Overexpression)| e_ |
| Medium  | C-Source, N-Source, P-Source, S-Source, Respiration, Trace Metals  | m_ |
| Secretion/ Production  | Metabolite Secretion, Accumulation  | s_ |
| Yields  | P/O-ratio, Yxs, Yps, Ypo | y_ |

# Data File Format:
The filename should simply consist of letters or digits separated by underscores. Any set of these characters of the filename after the prefix, will be used as the experiment ID. This is what will be visible on the report.

Example file name: "e_M9_glucose.csv"

## Example file structure:
|Gene ID|Growth Rate|
|---|---|
|b0025|0|
|b0418|0.183|

Note: It is important to use the same gene IDs that are used by the model!

# Configuration File Format:
As an optional input, memote supports the use of YAML formatted configuration files. Here a user can specify the details of the conditions used for a given experiment. 

## Configuration Template:

    Medium: 
            filename:
                known_medium.csv
            replace_components:
                -metabolite_id_2b_replaced:
                    metabolite_replacement # Single replacement
                    # or
                    [metabolite_id1, metabolite_id2, metabolite_id3] # List replacement
                    # or
                    -1 # Removing metabolite_id_2b_replaced

    Objective:
            -reaction_id
            # or
            -Optlang_Obj_Function.json
    Regulation:
            -Ratio Constraint Definion

For instance, if the gene essentiality study was carried out in a special medium the model's constrains on uptake reactions have to be adapted. So, instead of using M9 minimal medium and glucose, a user has used a different carbon source: "e_M9_mannose.csv".

Since the metabolic model is by default set up to use glucose, it makes sense to write a more specific configuration file: "e_M9_mannose.yml"

Note: It is important that the filename is identical to the data file of the corresponding experiment!

## Example file structure:
    M9_mannose:
        Medium: -M9.yml
                -c-source: man

Note: Omitting the principal parameters [Medium, Objective, Regulation] of a config file or the config file itself will lead to memote using the default model settings!