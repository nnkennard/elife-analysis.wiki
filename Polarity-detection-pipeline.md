# Setup

Clone this repository, then follow these steps:

## Set up environment
```
conda create --name elife_env python=3.8
conda activate elife_env
python -m pip install -r requirements.txt
python -c 'import stanza; stanza.download("en")'
```

## Get DISAPERE data
```
wget https://raw.githubusercontent.com/nnkennard/DISAPERE/main/DISAPERE.tar.gz
tar -zxvf DISAPERE.tar.gz
mv DISAPERE data/
rm DISAPERE.tar.gz
```

## Preprocessing
```
cd polarity_classification
python 00_pre_preprocess_disapere.py -d ../data/DISAPERE/ -o preprocessed/

python 01_preprocess.py --skip_split -d preprocessed/disapere_train/
python 01_preprocess.py --skip_split -d preprocessed/disapere_dev/
python 01_preprocess.py --skip_split -d preprocessed/disapere_test/

python 01_preprocess.py -d preprocessed/elife_mini/ -u ../data/elife_mini/
```

## Train dependency path classifier on DISAPERE, predict on eLife
```
python 02_train_eval_deps.py -m train -d preprocessed/disapere_train/
python 02_train_eval_deps.py -m predict -d preprocessed/elife_mini/
```

## Train BERT classifier on DISAPERE, predict on eLife
```
python 03_train_eval_bert.py -m train -d preprocessed/disapere_train/
python 03_train_eval_bert.py -m predict -d preprocessed/elife_mini/
```

## Display eLife results
```
python 04_summarize.py -d preprocessed/elife_mini/
```

Results can be viewed by opening `preprocessed/elife_mini/viewer/index.html` in a browser.

# Data format

Create a folder in `data/` for each new dataset. e.g. if your dataset is called `trial_1`, data files should be saved in `data/trial_1`.
Preprocessing steps will attempt to read read review text from all files that match `data/trial_1/*.json`

Data should be provided in one or more json files in this format:
```
[
  {
    "review_id": "review_id_1",
    "review_text": "The authors convincingly demonstrate rotational asymmetry in human centrosome centrioles..."
  },
  {
    "review_id": "review_id_2",
    "review_text": "The data appear too preliminary for immediate publication in eLife..."
  },
  {
    "review_id": "review_id_3",
    "review_text": "Critical to the central points of the paper are the asymmetric localization of..."
  }
]
```

The review ids can be any text, they just have to be unique over the dataset. 
