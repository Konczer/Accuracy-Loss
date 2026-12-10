# Accuracy-Loss



<img align="right" src="img/ALfit.png" alt="Fit image" width="380">

A small project exploring simple functional forms relating downstream task accuracy to pre-training loss.


The proposed three-parameter form is

$$
A(L)=
\left[
\frac{1}{2}
+
\frac{1}{\pi}
\arctan\left(e^{-(L-L_0)/D}\right)
\right]^d.
$$

<br clear="right">

The functional form is motivated by a simple toy model with the following causal picture:

<p align="center">
  <img src="img/causal_graph.svg" alt="Toy-model causal graph" width="360">
</p>

This toy model motivates the proposed accuracy–loss relationship; for the derivation and further details, see the [PDF](https://raw.githubusercontent.com/Konczer/Accuracy-Loss/main/pdf/Accuracy_and_Loss-6.pdf).

## Components

- [Accuracy and Loss — PDF](https://github.com/Konczer/Accuracy-Loss/blob/main/pdf/Accuracy_and_Loss-6.pdf) ([raw PDF](https://raw.githubusercontent.com/Konczer/Accuracy-Loss/main/pdf/Accuracy_and_Loss-6.pdf))
- [Mathematica: Extract Accuracy–Loss Data](https://github.com/Konczer/Accuracy-Loss/blob/main/WLNotebooks/ExtractAccuracyLossData.nb)
- [Mathematica: Accuracy–Loss Prototype](https://github.com/Konczer/Accuracy-Loss/blob/main/WLNotebooks/AccuracyLossPrototype.nb)
- [Jupyter: Accuracy–Loss Prototype](https://github.com/Konczer/Accuracy-Loss/blob/main/JupyterNotebook/AccuracyLossPrototype.ipynb)
- `csv/GSM8K_accuracy_loss.csv` — digitized GSM8K accuracy–loss data.

The empirical example is based on data from [Du et al., *Understanding Emergent Abilities of Language Models from the Loss Perspective*](https://arxiv.org/abs/2403.15796).

## Inspiration

This project was inspired by a talk in November 2025 at the University of Cambridge, [*Extrapolating model performance across training horizons*](https://talks.cam.ac.uk/talk/index/235297/) by [Kris Cao](https://kriscao.github.io/about/).

## Acknowledgements

Thanks to [Kris](https://kriscao.github.io/about/) and [Anita](https://anitavero.github.io/) for discussions and feedback on this project.