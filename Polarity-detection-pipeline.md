
```
conda create --name elife_env python=3.8
conda activate elife_env
python -m pip install -r requirements.txt
python -c 'import stanza; stanza.download("en")'

wget https://raw.githubusercontent.com/nnkennard/DISAPERE/main/DISAPERE.tar.gz
tar -zxvf DISAPERE.tar.gz
mv DISAPERE data
rm DISAPERE.tar.gz

cd polarity_classification
mkdir -p preprocessed/disapere
python pre_preprocess_disapere.py -d ../data/DISAPERE/ -o preprocessed/

python preprocess.py --skip_split -d preprocessed/disapere_train/
python preprocess.py --skip_split -d preprocessed/disapere_dev/
python preprocess.py --skip_split -d preprocessed/disapere_test/

python preprocess.py -d preprocessed/elife -u ../data/elife_reviews/

python train_eval_bert.py -m train -d DISAPERE/final_dataset/
python train_eval_bert.py -m predict -d elife_reviews/
```

temp requirements
stanza

