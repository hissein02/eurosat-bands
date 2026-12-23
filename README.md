# eurosat-bands

An experimental study of how spectral band selection affects land cover classification and model robustness using Sentinel-2 multispectral imagery and ResNet-18.

## Research questions

An RGB image has three channels: red, green and blue. Sentinel-2 records 13 spectral bands, including near-infrared and short-wave infrared, which the human eye can't see.

1. Do the additional spectral bands improve land cover classification compared with RGB imagery?
2. How does a model behave when some of its input bands are missing?

## Key findings

- The additional bands help. Classification accuracy goes from 93.2% with RGB imagery to 96.7% with all 13 bands.
- Near-infrared accounts for most of that gain.
- Every model degrades sharply when a band it was trained with is missing.
- It is mostly better to train on the bands that will be available than to train on all 13 and mask the missing ones.

## Why other bands can help

Surfaces such as water, vegetation and roofs reflect each wavelength differently. Two areas that look alike in RGB can therefore look different in infrared.

![A healthy and an unhealthy tree reflecting light](images/nasa_ndvi.jpg)

*Healthy vegetation reflects more near-infrared and less visible light than unhealthy vegetation. Illustration by Robert Simmon, [NASA Earth Observatory](https://science.nasa.gov/earth/earth-observatory/measuring-vegetation-ndvi-evi).*

## Dataset

[EuroSAT](https://zenodo.org/records/7711810), a public land cover classification dataset.

| | |
|---|---|
| Images | 27,000 |
| Classes | 10, such as forest, river, highway or residential |
| Satellite | Sentinel-2A |
| Coverage | around cities in 34 European countries |
| Period | all through the year, between 2015 and 2017 (no exact dates are given) |
| Image size | 64 x 64 pixels, about 640 m x 640 m on the ground |
| Format | GeoTIFF files with 13 bands |

One RGB example per class:

![One example of each of the 10 types of land](images/examples_rgb.png)

*From the EuroSAT dataset (Copernicus Sentinel-2 data). Some look dark or bluish because of atmospheric haze.*

## Method

- Model: ResNet-18, trained from scratch for 20 epochs with the Adam optimiser and random flips.
- Split: 70% training, 15% validation and 15% test, stratified by class and shared by all experiments.
- Preprocessing: each band is normalised using the mean and standard deviation of the training set.
- Input configurations: RGB, RGB + near-infrared, and all 13 bands.
- Each configuration is trained with 3 random seeds. The weights with the best validation macro-F1 are kept, and test scores are averaged over the 3 runs.

## Results

| Input configuration | Classification accuracy | Macro-F1 |
|---|---|---|
| RGB | 93.2% | 0.931 |
| RGB + near-infrared | 96.1% | 0.960 |
| All 13 bands | 96.7% | 0.967 |

Macro-F1 is the unweighted average of the F1 score of each class, from 0 to 1.

![Macro-F1 for each set of bands](results/bands_macro_f1.png)

Every class improves on average with more bands. River gains the most from near-infrared, and permanent crops (orchards, vineyards) gain the most from all 13 bands.

![Change in F1 for each land type](results/bands_per_class.png)

## Spectral band ablation study

The trained models are evaluated again with some bands masked in the test images, without retraining. A masked band is replaced by its training set mean. This imitates a sensor that doesn't provide that band.

### 13-band models

![Macro-F1 when one group of bands is hidden](results/missing_macro_f1.png)

![Macro-F1 when one band is hidden](results/missing_single_band.png)

- Masking any group of bands lowers macro-F1 by at least 0.12.
- B12 (short-wave infrared) is the band the models rely on most, followed by red and blue.
- Relying on a band is not the same as needing it. The RGB + near-infrared model never saw B12 and still reaches 0.960.

### Models with fewer bands

| Masked band | RGB | RGB + near-infrared | All 13 bands |
|---|---|---|---|
| None | 0.931 | 0.960 | 0.967 |
| Red | 0.453 | 0.558 | 0.714 |
| Green | 0.466 | 0.646 | 0.793 |
| Blue | 0.503 | 0.588 | 0.731 |
| Near-infrared | not used | 0.488 | 0.824 |

Macro-F1, averaged over 3 runs. Models with fewer input bands are not more robust: the 13-band model degrades less, probably because more information remains when one band is masked.

### Masking compared with training on the available bands

| Bands available | 13-band model, others masked | Model trained on these bands |
|---|---|---|
| RGB | 0.238 | 0.931 |
| RGB + near-infrared | 0.292 | 0.960 |

## Comparison with the EuroSAT authors

The authors [also compared band combinations](https://arxiv.org/abs/1709.00029). With RGB imagery they report 98.57% classification accuracy, against my 93.2%. They used ResNet-50 pre-trained on everyday photos, and 80% of the images for training. Trained from scratch, their ResNet-50 reaches 95.32%.

In their results near-infrared did not help. Their setup differs: near-infrared replaced one of the RGB channels, while I added it as a fourth.

## Limitations

- The split is random, so neighbouring areas can appear in both training and test sets. Scores would probably be lower on a new region.
- Only 3 runs per configuration, with a single architecture.
- Masking is artificial: the models never saw a masked band during training.

## Conclusion

It is mostly better to train a model on the bands that will actually be available than to train on all of them and mask what is missing. This doesn't mean fewer bands is better:

- When all 13 bands are available, using them gives the best score (0.967).
- On Sentinel-2, RGB + near-infrared comes close (0.960) with only four bands. These four are common on other satellites, but I only tested one sensor. Others can differ in spectral response, spatial resolution and calibration, so this would need testing on their data.
- No model coped well with losing a band it was trained with.

These results come from one small model trained from scratch on data from one satellite. I didn't test another sensor, or training with bands randomly masked so the model learns to cope, which could change the picture.

## How to run it

You need [uv](https://docs.astral.sh/uv/).

1. Install the dependencies: `uv sync`
2. Download `EuroSAT_MS.zip` (about 2 GB) from [Zenodo](https://zenodo.org/records/7711810).
3. Put it in a `data/` folder and unzip it there, so that you get `data/EuroSAT_MS/Forest/` and so on.
4. Open the notebooks in `notebooks/` (for example in VS Code), select the `.venv` kernel and run them in order.

| Notebook | What it does |
|---|---|
| `01_explore.ipynb` | first look at the images |
| `02_baseline.ipynb` | RGB baseline and the train/validation/test split |
| `03_bands.ipynb` | comparison of the three input configurations |
| `04_missing_bands.ipynb` | spectral band ablation study |

Training all the models takes under an hour on an Apple Silicon Mac. Trained models are saved in `checkpoints/`, so they are not trained again the next time.

## Credits

- Dataset: P. Helber, B. Bischke, A. Dengel, D. Borth, "EuroSAT: A Novel Dataset and Deep Learning Benchmark for Land Use and Land Cover Classification", IEEE Journal of Selected Topics in Applied Earth Observations and Remote Sensing, 2019.
- Images: Copernicus Sentinel-2 data.
