# Bioinformatics Foundations Assignment  
## Exploring Genome Annotation Files (GFF3) Using Unix  

---

## Overview  
This project explores genome annotation data in **GFF3 format** obtained from the Ensembl database. Using Unix command-line tools, the structure of the genome annotation file is analyzed, summarized, and interpreted. All steps are fully reproducible.

---

## Repository Structure  

```
assignment_directory/
├── README.md
└── images/
    ├── igv_view1.png
    └── igv_view2.png
```

## Organism Information  

**Scientific Name:** *Homo sapiens*  

**Description:**  
*Homo sapiens* is the species of modern humans with a genome of ~3.2 billion base pairs. It contains protein-coding and non-coding regions, with complex regulatory mechanisms. The genome is diploid and extensively studied for biomedical and evolutionary research.  

**Expected Chromosome Number:**  
23 pairs (22 autosomes + XX/XY)

---

## Download Command  

```bash
wget https://ftp.ensembl.org/pub/current_gff3/homo_sapiens/Homo_sapiens.GRCh38.113.gff3.gz
```

---

##  Unix Analysis  

### Decompress
```bash
gunzip Homo_sapiens.GRCh38.113.gff3.gz
```

### Chromosomes
```bash
grep "##sequence-region" Homo_sapiens.GRCh38.113.gff3 | wc -l
```

### Total Features
```bash
grep -v "^#" Homo_sapiens.GRCh38.113.gff3 | wc -l
```

### Genes
```bash
grep -v "^#" Homo_sapiens.GRCh38.113.gff3 | awk '$3=="gene"' | wc -l
```

### Top Feature Types
```bash
grep -v "^#" Homo_sapiens.GRCh38.113.gff3 | cut -f3 | sort | uniq -c | sort -nr | head -10
```

---

## IGV Visualization  

Load GRCh38 genome in IGV and import the GFF3 file.

---

## 📚 References  

- https://ftp.ensembl.org/pub/current_gff3/  
- https://github.com/The-Sequence-Ontology/Specifications/blob/master/gff3.md  

---

## 🏁 Conclusion  

The human genome is highly annotated, reflecting biological complexity and extensive research.
