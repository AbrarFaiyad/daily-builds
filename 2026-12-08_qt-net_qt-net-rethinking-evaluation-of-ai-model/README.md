# QT-Net: Rethinking Evaluation of AI Models in Atomic Chemical Space

## Executive summary

QT-Net is a machine-learning framework for predicting atomic and molecular properties from chemical structures. Its evaluation protocol distinguishes unfamiliar atomic environments from unfamiliar molecular structures, exposing generalization errors that conventional dataset splits can conceal. This CPU-only learning kit adapts that evaluation idea to sodium chloride coordination environments using synthetic atomic structures, SOAP descriptors, clustering, and ridge regression. You will compare conventional random sampling with an environment-cluster holdout while keeping training sizes and test examples identical. This demonstrates how to diagnose extrapolation risks in machine-learning interatomic potentials. It uses QT-Net's evaluation principle, not its original neural networks or quantum-mechanical datasets.

Run it: `pip install -r requirements.txt` then open `demo.ipynb`

This kit is AI-generated, educational, and unreviewed.
