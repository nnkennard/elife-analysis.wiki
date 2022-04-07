
```
conda create ... # TODO: Make requirements file

wget https://raw.githubusercontent.com/nnkennard/DISAPERE/main/DISAPERE.tar.gz
tar -zxvf DISAPERE.tar.gz

python train_eval_bert.py -m train -d DISAPERE/final_dataset/
python train_eval_bert.py -m predict -d elife_reviews/
```

