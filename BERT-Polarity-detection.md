
```
conda create --name elife_env python=3.8
conda activate elife_env
python -m pip install -r requirements.txt

wget https://raw.githubusercontent.com/nnkennard/DISAPERE/main/DISAPERE.tar.gz
tar -zxvf DISAPERE.tar.gz
mv DISAPERE data
rm DISAPERE.tar.gz

python train_eval_bert.py -m train -d DISAPERE/final_dataset/
python train_eval_bert.py -m predict -d elife_reviews/
```

