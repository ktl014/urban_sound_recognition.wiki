# Welcome to the urban_sound_recognition wiki!

Launch spawner through datahub.ucsd.edu
* Select option 3 with the GPU

Clone the Github Repo onto the server
* Click the `new` tab in the top right corner and select terminal
* Clone the repo. (fetch all the branches using `git fetch origin`
```
git clone https://github.com/ktl014/urban_sound_recognition.git
```

Copy dataset to the server
Below is an example of me copying my UrbanSound8K dataset to `urban_sound_recognition/dataset` on the remote server.
```
scp -r dataset/UrbanSound8K ktl014@dsmlp-login.ucsd.edu:urban_sound_recognition/dataset
```

# Preprocessing dataset
Given the large scale preprocessing, we prepare the dataset in a separate step before training and testing.
Below is an example of using `prepare_db.py` to prepare a dataset on Fold 4.
```
python prepare_db.py --root_dir /Users/ktl014/PycharmProjects/urban_sound_recognition --fold 4
```
This will save a `fold4_features.npy` and `fold4_labels.npy` to your `urban_sound_recognition/data/folds`.
Right now the script is only capable of saving 1 fold for each dataset and can't combine them.

# Running a classification experiment
Run `python data/data_lodder.py` to generate preprocessed folds and set how you'd like it.
In the example, we are generating a fold1 dataset that will be saved to `data/folds/fold<ID>_features.npy`
```
# Initialize parameters
batch_size = 1
fold = [1]

# Initialize dataloader
loader = get_dataloader(fold=fold, batch_size=batch_size, save=True)
```

Run `python training_lstm.py` to train and test the classifier. Below is a breakdown of the arguments:

In addition, we have a realistic example, where the moutain wil be taking place
```
python training_lstm.py -e 1 --useGPU_f --batchSize 1
```


