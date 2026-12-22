# eurosat-bands

A small student project to learn how to work with satellite images.

## The question

A normal photo is made of three colours: red, green and blue. The Sentinel-2 satellite records 13 layers, called bands, including kinds of light we can't see, such as infrared.

Does that extra information help a computer recognise what kind of land is in a picture? And what happens if some of it is missing?

For example, a field and a forest can both look green in a photo, but may look different in infrared. I want to check how much that matters. If the normal photo turns out to be almost enough, that is an answer too.

## How it works

A satellite takes pictures of the ground by measuring the sunlight that bounces back. It measures different kinds of light separately, including some our eyes can't see. Water, fields, forests and roofs don't bounce back these kinds of light in the same way.

![A healthy and an unhealthy tree reflecting light](images/nasa_ndvi.jpg)

*Example with plants: the healthy tree sends back more near-infrared and less visible light. Illustration by Robert Simmon, [NASA Earth Observatory](https://science.nasa.gov/earth/earth-observatory/measuring-vegetation-ndvi-evi).*

The idea is to show a computer many pictures with their label ("forest", "river"...) so it learns to guess the label of new ones. Then I change which kinds of light it is allowed to see, and compare.

## The data

[EuroSAT](https://zenodo.org/records/7711810), made by Helber et al. ([paper](https://arxiv.org/abs/1709.00029)):

- 27,000 pictures from the European satellite Sentinel-2A, around cities in 34 European countries
- Taken all through the year, between 2015 and 2017 (the paper gives no exact dates)
- Each picture is 64 x 64 pixels, about 640 m x 640 m on the ground
- Each one is a GeoTIFF file (an image that also knows where it is on Earth) with 13 layers
- 10 types of land, such as forest, river, highway or residential. The labels come from a European land map from 2012 and were checked by hand

## What others found

The authors of the dataset [already compared a few band combinations](https://arxiv.org/abs/1709.00029), and the normal photo did very well: 98.57% accuracy, against 98.30% with near-infrared and 97.05% with short-wave infrared (each version used three bands). I want to check this myself, and also try all 13 bands and see what happens when some are removed.

## My results so far

I train the same model (ResNet-18, from scratch) three times for each set of bands, and average the scores on 4,050 test pictures.

| What the model sees | Accuracy | Macro-F1 (average) | Macro-F1 (lowest to highest run) |
|---|---|---|---|
| Normal photo (RGB) | 93.2% | 0.931 | 0.918 to 0.941 |
| RGB + near-infrared | 96.1% | 0.960 | 0.959 to 0.961 |
| All 13 bands | 96.7% | 0.967 | 0.965 to 0.968 |

Macro-F1 is a score from 0 to 1 where each land type counts the same.

![Macro-F1 for each set of bands](results/bands_macro_f1.png)

- The extra bands help, and near-infrared gives most of the gain.
- Every land type does better on average with them. Rivers gain the most from near-infrared, permanent crops (orchards, vineyards) from all 13 bands.

![Change in F1 for each land type](results/bands_per_class.png)

My score with the normal photo is lower than the authors', probably because they used a bigger model (ResNet-50) [pre-trained on everyday photos](https://arxiv.org/abs/1709.00029) and trained on 80% of the pictures. I use a smaller model, start from scratch and train on 70%.

## Limits

- The split is random, so pictures of neighbouring places can end up in both training and test. The scores are probably higher than on a completely new area.
- Only 3 runs per set of bands, and only one model.
- A pre-trained model might gain less from the extra bands.

## Plan

1. Look at the data (done)
2. Train a model using only the normal photo (done)
3. Train the same model with the extra bands and compare (done)
4. Remove some bands and see what gets worse
5. Write down what I found

## How to run it

You need [uv](https://docs.astral.sh/uv/).

1. Install the dependencies: `uv sync`
2. Download `EuroSAT_MS.zip` (about 2 GB) from [Zenodo](https://zenodo.org/records/7711810).
3. Put it in a `data/` folder and unzip it there, so that you get `data/EuroSAT_MS/Forest/` and so on.
4. Open the notebooks in `notebooks/` (for example in VS Code), select the `.venv` kernel and run them in order:
   - `01_explore.ipynb`: a first look at the pictures
   - `02_baseline.ipynb`: the model with the normal photo only (also creates the train/val/test split)
   - `03_bands.ipynb`: the comparison of the three sets of bands

Training all the models takes under an hour on an Apple Silicon Mac. Trained models are saved in `checkpoints/`, so running a notebook again doesn't train them again.

## Credits

- Dataset: P. Helber, B. Bischke, A. Dengel, D. Borth, "EuroSAT: A Novel Dataset and Deep Learning Benchmark for Land Use and Land Cover Classification", IEEE Journal of Selected Topics in Applied Earth Observations and Remote Sensing, 2019.
- Images: Copernicus Sentinel-2 data.
