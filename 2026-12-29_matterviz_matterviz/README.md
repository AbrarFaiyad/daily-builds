# MatterViz learning kit: pseudopotential cutoffs on a synthetic cell

## Executive summary

MatterViz is an MIT-licensed JavaScript and Svelte visualization library for materials science. Its pseudopotential viewer parses Quantum ESPRESSO UPF and VASP POTCAR files. The problem it addresses: choosing a pseudopotential and a plane-wave cutoff for DFT, where 'stringent' profiles need much higher cutoffs. According to the developer's announcement, its comparison page shows hafnium's valence rising from 12 to 26 electrons and its recommended cutoff from 789 eV to 1800 eV; that page was not testable here. This demo cannot run MatterViz, which is JavaScript. Instead it uses made-up pseudopotential headers and a plane-wave counting estimate on a small synthetic cell to show how the cutoff changes computational cost. Every number shown is computed here from synthetic inputs.

## Run it

Run it: `pip install -r requirements.txt` then open `demo.ipynb`

> **Notice:** This kit is AI-generated, educational, and unreviewed. Its numbers come from made-up synthetic inputs and are not MatterViz output, PseudoDojo data, or hafnium results.
