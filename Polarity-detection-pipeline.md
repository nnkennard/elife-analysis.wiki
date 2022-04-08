Clone this repository, then follow these steps:

Set up environment
```
conda create --name elife_env python=3.8
conda activate elife_env
python -m pip install -r requirements.txt
python -c 'import stanza; stanza.download("en")'
```

Get DISAPERE data
```
wget https://raw.githubusercontent.com/nnkennard/DISAPERE/main/DISAPERE.tar.gz
tar -zxvf DISAPERE.tar.gz
mv DISAPERE data
rm DISAPERE.tar.gz
```

Preprocessing
```
cd polarity_classification
python 00_pre_preprocess_disapere.py -d ../data/DISAPERE/ -o preprocessed/

python 01_preprocess.py --skip_split -d preprocessed/disapere_train/
python 01_preprocess.py --skip_split -d preprocessed/disapere_dev/
python 01_preprocess.py --skip_split -d preprocessed/disapere_test/

python 01_preprocess.py -d preprocessed/elife_mini/ -u ../data/elife_mini/
```

Train dependency path classifier on DISAPERE, predict on eLife
```
python 02_train_eval_deps.py -m train -d preprocessed/disapere_train/
python 02_train_eval_deps.py -m predict -d preprocessed/elife_mini/
```

Train BERT classifier on DISAPERE, predict on eLife
```
python 02_train_eval_bert.py -m train -d preprocessed/disapere_train/
python 02_train_eval_bert.py -m predict -d preprocessed/elife_mini/
```
