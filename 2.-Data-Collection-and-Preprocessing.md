<h1>Data Collection & Preprocessing</h1>

<h2> Information about Data Sources </h2>

<h3><i>MYC Protein Structure Data</i></h3>
<h3><i>Experimentally-Derived Small Molecule Data</i></h3>
<h3><i>Generated Data</i></h3>

***
<details>
<summary>
<h2>Experimentally Derived Data </h2>
</summary>

* Description of the data; mention original sources, including info about the Broad Institute HTS and why keeping those inactives.
* How much of each label (Active/Inactive), and maybe brief discussion on what impact that can have on project.

<h3><i>Formatting and Filtering Steps</h3></i>
<i>Converting to SMILES</i>

<i>Initial Filters</i>

* Remove all entries with 'null' chemical ID
* Remove all entries with 'Unspecified,' 'null,' or '' activity
* Remove all entries marked 'Active' with no confirmatory assay


<i>Converting to 3D structures</i>
<h3><i>Separating into Active and Inactive Datasets</h3></i>
</details>

<details>
<summary>
<h2>Generated Data</h2>
</summary>

* Brief description of data: how much, etc.

<h3><i>Generation Steps</h3></i>
<i>DUD-E/DUDE-Z vs DeepCoy?</i>

* Description of each program, pros/cons

<h3><i>Filtering and Processing</h3></i>

* Enter steps for selecting which decoys to keep

</details>

<details>
<summary>
<h2>Protein Data</h2>
</summary>
<h3><i>Processing with Chimera</h3></i>
<h3><i>(Possibly) Procedure for converting SMILES to sdf/mol2? </h3></i>

</details>