# eurosat-bands

A small student project to learn how to work with satellite images.

## The question

A normal photo has three colours: red, green and blue. The Sentinel-2 satellite records 13 layers, called bands, including kinds of light we can't see, such as infrared.

Do these extra bands help a computer recognise the type of land in a picture? And what happens if some of them are missing?

## Short answer

- Yes, they help. The model gets 93.2% of pictures right with the normal photo, and 96.7% with all 13 bands.
- Near-infrared, a light just beyond red, gives most of that gain.
- Every model does much worse if a band it learned with is missing.

## Why other light can help

A satellite measures the sunlight that bounces back from the ground. Water, fields, forests and roofs don't bounce back each kind of light in the same way. So two places that look alike in a photo can look different in infrared.

![A healthy and an unhealthy tree reflecting light](images/nasa_ndvi.jpg)

*The healthy tree sends back more near-infrared and less visible light than the unhealthy one. Illustration by Robert Simmon, [NASA Earth Observatory](https://science.nasa.gov/earth/earth-observatory/measuring-vegetation-ndvi-evi).*

## The pictures

They come from [EuroSAT](https://zenodo.org/records/7711810), a public dataset.

| | |
|---|---|
| Number of pictures | 27,000 |
| Types of land | 10, such as forest, river, highway or residential |
| Satellite | Sentinel-2A |
| Where | around cities in 34 European countries |
| When | all through the year, between 2015 and 2017 (no exact dates are given) |
| Size | 64 x 64 pixels, about 640 m x 640 m on the ground |
| Format | GeoTIFF files with 13 bands |

One picture of each type, as a normal photo:

![One example of each of the 10 types of land](images/examples_rgb.png)

*From the EuroSAT dataset (Copernicus Sentinel-2 data). Some look dark or bluish because of the haze in the air.*

## What I did

I showed a small model (ResNet-18) pictures with their type of land, so it learns to guess the type of new ones. It learned from 70% of the pictures, and I scored it on 15% it had never seen. The other 15% were used to check progress while training.

I trained it with three different inputs, three times each, and averaged the scores.

## Results

| What the model sees | Pictures guessed right | Macro-F1 |
|---|---|---|
| Normal photo | 93.2% | 0.931 |
| Normal photo and near-infrared | 96.1% | 0.960 |
| All 13 bands | 96.7% | 0.967 |

Macro-F1 is a score from 0 to 1 that gives each type of land the same weight. Higher is better.

![Macro-F1 for each set of bands](results/bands_macro_f1.png)

Every type of land did better with more bands. Rivers gained the most from near-infrared. Orchards and vineyards gained the most from all 13 bands.

![Change in F1 for each land type](results/bands_per_class.png)

## When bands are missing

I took the models trained with all 13 bands and hid some bands in the test pictures, without training again. This imitates using the model with a satellite that doesn't record them.

![Macro-F1 when one group of bands is hidden](results/missing_macro_f1.png)

![Macro-F1 when one band is hidden](results/missing_single_band.png)

- Hiding any group of bands lowers the score a lot.
- The model relies most on B12, a short-wave infrared band. Red and blue come next.
- Relying on a band is not the same as needing it. The model trained with only the photo and near-infrared never saw B12 and still scored 0.960.

I also hid one band at a time from the models with fewer bands, to see if they cope better. They don't:

| Hidden band | Normal photo | With near-infrared | All 13 bands |
|---|---|---|---|
| Nothing | 0.931 | 0.960 | 0.967 |
| Red | 0.453 | 0.558 | 0.714 |
| Green | 0.466 | 0.646 | 0.793 |
| Blue | 0.503 | 0.588 | 0.731 |
| Near-infrared | not used | 0.488 | 0.824 |

These are macro-F1 scores, averaged over three models. The 13-band model copes better, probably because it has more information left when one band is gone.

## Comparison with the authors

The people who made the dataset [also tested different bands](https://arxiv.org/abs/1709.00029). Their setup was not the same as mine.

| | What they did | What I did |
|---|---|---|
| Model | ResNet-50, a bigger model | ResNet-18, a smaller model |
| Starting point | already trained on everyday photos | trained from zero |
| Pictures used to learn | 80% | 70% |
| Near-infrared test | three bands, with near-infrared taking the place of one colour | all three colours, plus near-infrared |

Their scores:

| What their model saw | Pictures guessed right |
|---|---|
| Normal photo | 98.57% |
| With near-infrared | 98.30% |
| With short-wave infrared | 97.05% |

Their scores are higher than mine. A model that has already learned from everyday photos starts with an advantage. When they trained ResNet-50 from zero on 70% of the pictures, it got 95.32% with the normal photo, closer to my 93.2%.

For them, near-infrared did not help, while for me it did. This may be because they replaced a colour and I added a band, or because their model was already used to colour photos. I haven't tested which.

## Limits

- The pictures are split at random, so neighbouring places can end up in both learning and testing. The scores would probably be lower on a completely new area.
- I only trained each version three times, with one model.
- Hiding a band is artificial: the model never saw a hidden band while learning.

## Conclusion

The normal photo already does well, and the extra bands make it better, mostly thanks to near-infrared. A model expects all the bands it learned with, however many there are. For a satellite with fewer bands, I would train a new model on those bands. The photo plus near-infrared is a good choice, since it needs only four common bands and scored almost as well as all 13.

These results come from one small model trained from zero, so another setup could give different ones.

## How to run it

You need [uv](https://docs.astral.sh/uv/).

1. Install the dependencies: `uv sync`
2. Download `EuroSAT_MS.zip` (about 2 GB) from [Zenodo](https://zenodo.org/records/7711810).
3. Put it in a `data/` folder and unzip it there, so that you get `data/EuroSAT_MS/Forest/` and so on.
4. Open the notebooks in `notebooks/` (for example in VS Code), select the `.venv` kernel and run them in order.

| Notebook | What it does |
|---|---|
| `01_explore.ipynb` | a first look at the pictures |
| `02_baseline.ipynb` | the model with the normal photo only, and the split of the pictures |
| `03_bands.ipynb` | the comparison of the three inputs |
| `04_missing_bands.ipynb` | what happens when bands are hidden |

Training all the models takes under an hour on an Apple Silicon Mac. Trained models are saved in `checkpoints/`, so they are not trained again the next time.

## Credits

- Dataset: P. Helber, B. Bischke, A. Dengel, D. Borth, "EuroSAT: A Novel Dataset and Deep Learning Benchmark for Land Use and Land Cover Classification", IEEE Journal of Selected Topics in Applied Earth Observations and Remote Sensing, 2019.
- Images: Copernicus Sentinel-2 data.
