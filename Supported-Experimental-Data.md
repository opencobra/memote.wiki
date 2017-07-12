Currently, memote only supports data from gene essentiality studies. However, we intend to expand on the types of supported experiments. This article gives a brief introduction to the file and naming requirements.

# Types of Experiments:
For now, we plan to support four principal types of experiments and their corresponding datasets. Each type is stored in their own folder in `data/experiments/`. Memote supports reading csv, tsv, xls, xlsx files.

| Type of Experiment  | Examples  | Required Subfolder  |
|---|---|---|
| Gene Manipulation  | Essentiality, Knockdown, (Overexpression)| /essentiality |
| Growth Studies  | Growth on various C-Sources, N-Sources, P-Sources, S-Sources, Respiration, Trace Metals  | /growth |
| Secretion | Metabolite Secretion, Accumulation  | /secretion |
| Production  | Optimized product formation  | /production |
| Yields  | P/O-ratio, Yxs, Yps, Ypo | /yields |

# Data File Format:
The filename should simply consist of letters or digits separated by underscores because the filename will be used as the experiment ID and internally to handle the data. Users may specify a label using any unicode characters which is what will be visible on the plots in the report.

Example file name: "e_M9_glucose.csv"

## Example file structure:
|Gene ID|Growth Rate|
|---|---|
|b0025|0|
|b0418|0.183|

Note: It is important to use the same gene IDs that are used by the model!

# Configuration File Format:
As an optional input, memote supports the use of YAML formatted configuration files. Here a user can specify the details of the conditions used for a given experiment. In all types of experiments it is possible to change the objective and constraints by supplying either reaction IDs or Optlang constraint definitions in the form of .json files. With yield, secretion and essentiality experiments the medium has to be specified in the config.yml since changing the medium there constitutes a novel experiment. For growth studies and production experiments the media is defined within the tabular data files.

## Configuration Template:
    version: "0.1"
    experiments:
        Experiment_Id: #alphanumeric ID only, the same as the .csv for the experiment.
            Medium: "known_medium.csv"
            Objective:
                    -"single_reaction_id"
                    # or
                    -"Optlang_Obj_Function.json"
                    # or
                    - "list_of_multiple"
                    - "reaction_ids"
            Constraints:
                    -"ratio_constraint_definion.json"
            Label: "Plot-Ready Label" #can contain any symbol of regular text

For instance, if the gene essentiality study was carried out in a special medium the model's constrains on uptake reactions have to be adapted. So, instead of using M9 minimal medium and glucose, a user has used a different carbon source: "M9_mannose.csv". Carbon sources are defined in a simple .csv file in the folder /data/experiments/media.

Note: It is important that the experiment ID is identical to the data file (.csv) of the corresponding experiment!

## Example file structure:
    version: "1.4"
    experiments:
        e_strainXYZ_mannose:
            Medium: "m9_mannose.csv"
            Objective:
                    -"single_reaction_id"
                    # or
                    -"Optlang_Obj_Function.json"
                    # or
                    - "list_of_multiple"
                    - "reaction_ids"
            Regulation:
                    -"ratio_constraint_definion.json"
            Label: "Gene Essentiality, Strain XYZ, Mannose"

Note: Omitting the principal parameters [Medium, Objective, Regulation] of a config file or the config file itself will lead to memote using the default model settings!