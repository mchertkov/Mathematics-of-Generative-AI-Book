# Mathematics of Generative AI

**Michael (Misha) Chertkov · University of Arizona**

This repository is home to the **living version** of *Mathematics of Generative AI* and its companion Jupyter notebooks. I update the text and examples as I receive feedback from readers, including students who use the book in class.

## Read the book

- **World Scientific edition.** For the published book and its bibliographic information, see [World Scientific, DOI 10.1142/14943](https://doi.org/10.1142/14943). The book went to press in December 2026.
- **Living edition · December 29, 2026.** [Read the author’s 350-page PDF](./MathGenAI-LivingBook.pdf) or [download a copy](https://github.com/mchertkov/Mathematics-of-Generative-AI-Book/raw/refs/heads/main/MathGenAI-LivingBook.pdf). The living edition incorporates corrections from the World Scientific proof and updates the figures and examples. Its pagination differs from the published edition.
- **Companion code.** [Browse the notebooks](./notebook/). Choose an example from the text, run its notebook from a fresh kernel, and compare the output with the corresponding figure. Try changing one parameter and predicting the effect before you run it again.

## A correction to try in Chapter 2

In Figures 2.12–2.13, changing the angular speed of a planar rotation still gives commuting generators. Each is a scalar multiple of the same matrix. The integrated rotation is exact. Forward Euler introduces the small outward drift.

[Run the corrected notebook](./notebook/chapter2/ODEs/timeordered.ipynb) and halve the time step. How does the endpoint error change? Then try reversing the order of two shears. The December living edition includes the corrected explanation and plots. For comparison, the [January 23, 2026 snapshot](./MathGenAIBook-production01_23_26.pdf) contains the earlier example.

## Corrections and experiments

[Open an issue](https://github.com/mchertkov/Mathematics-of-Generative-AI-Book/issues/new) to flag an error, suggest a clearer explanation, or share a small reproducible experiment. Please include the edition or PDF date, chapter and section, and the relevant equation, figure, or notebook. For a computational result, include the steps you ran, what you expected, and what you observed.

Students should use their course submission system for assessed work. GitHub issues are public. Please leave out private information and unpublished assignments.

## Citing a version

For the published edition, cite Michael (Misha) Chertkov, *Mathematics of Generative AI*, World Scientific, [doi:10.1142/14943](https://doi.org/10.1142/14943). For a result that depends on the living text or code, also record the PDF date or link to the [specific Git commit](https://github.com/mchertkov/Mathematics-of-Generative-AI-Book/commits/main/) you used.
