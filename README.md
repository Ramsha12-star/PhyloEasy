# PhyloEasy

A web-based tool for automated phylogenetic analysis, built with Python and Django.

PhyloEasy takes a set of protein or nucleotide sequences and runs the full
pipeline — multiple sequence alignment, tree inference, and bootstrap support —
through a browser interface, with no command-line work required.

It was written to make the phylogenetic analysis behind
[PAHG](https://github.com/PAHG-Database/PAHG) tractable at scale: 221 human
multigene families, 1,247 genes and 15,231 protein sequences across metazoan
genomes.

Live instance: [phyloeasy.pahgncb.com](https://phyloeasy.pahgncb.com)

## Features

- Multiple sequence alignment from uploaded FASTA files
- Tree inference by neighbour-joining (NJ) and UPGMA
- Bootstrap resampling for branch support
- Tree visualisation and download in Newick format
- No installation required for end users — runs in the browser

## Installation

```bash
git clone https://github.com/Ramsha12-star/PhyloEasy.git
cd PhyloEasy
python -m venv venv
venv\Scripts\activate        # Windows
# source venv/bin/activate   # macOS / Linux
pip install -r requirements.txt
```

Create a `.env` file in the project root:

```
DJANGO_SECRET_KEY=your-secret-key-here
DEBUG=True
```

Then run:

```bash
python manage.py migrate
python manage.py runserver
```

Open http://127.0.0.1:8000 in your browser.

## Usage

1. Upload a FASTA file of protein or nucleotide sequences
2. Choose an alignment method and a tree-building method (NJ or UPGMA)
3. Set the number of bootstrap replicates
4. Run the analysis and download the resulting tree

## Built with

Python · Django · Biopython · HTML/CSS

## Citation

If you use PhyloEasy or PAHG, please cite:

> Azhar R, Malik MF, Arif R, et al. PAHG: the database of human multi-gene
> families. *BMC Genomic Data* 26, 74 (2025).
> https://doi.org/10.1186/s12863-025-01361-y

## Author

Ramsha Azhar — [github.com/Ramsha12-star](https://github.com/Ramsha12-star)
Developed as part of an MPhil in Bioinformatics, Quaid-i-Azam University, Islamabad.
