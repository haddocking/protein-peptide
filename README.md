# Protein-peptide dataset
================================================


References
---------

Protein-peptide docking dataset used in the following article:

**"A unified conformational selection and induced fit approach to protein-peptide docking."**
by Trellet M, Melquiond ASJ, Bonvin AMJJ. Mar 2013. PLoS One 8(3)
DOI: [10.1371/journal.pone.0058769](http://journals.plos.org/plosone/article?id=10.1371/journal.pone.0058769)

This is an extension of the PeptiDB benchmark published by London N. et al. 
DOI: [10.1016/j.str.2009.11.012](https://www.ncbi.nlm.nih.gov/pubmed/20159464)

The dataset contains:
- 98 protein-peptide bound complexes (list in bound-complexes.list)
- 59 receptor unbound forms (list in unbound-complexes.list)
- 98 peptide unbound forms

The restraints to guide the docking are based on:
- protein binding site as active (defined with a 5A cutoff)
- peptide defined as fully passive


WHISCY-predicted restraints
---------

`XXXX_whiscy-<sel>.tbl` are ambiguous restraints from WHISCY 1.7.0 interface
predictions on the bound receptor (`XXXX_r_b.pdb`), mapped onto the unbound
receptor (`XXXX_r_u.pdb`) when there is one, otherwise in the numbering of the
bound receptor (39 complexes, see `unbound-complexes.txt`). Receptor active
residues are restrained to the peptide (segid B), which is fully passive:
- `top10` / `top20`: the 10 or 20 best-scored surface residues are active
  (98 complexes);
- `cutoff`: residues scoring >= 0.18 are active (87 complexes; none for the
  11 receptors without a residue above the cutoff).
