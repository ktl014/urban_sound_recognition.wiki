# Welcome to the urban_sound_recognition wiki!

Launch spawner through datahub.ucsd.edu
* Select option 3 with the GPU

Clone the Github Repo onto the server
* Click the `new` tab in the top right corner and select terminal
* Clone the repo. (fetch all the branches using `git fetch origin`
```
git clone https://github.com/ktl014/urban_sound_recognition.git
```

# Virtual Env Set Up
```
pip install --user librosa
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

Available through my [googledrive](https://drive.google.com/open?id=1oFsnZm_P_0yjjCqbud_kSqqxJHAFzirG) is a preprocessed fold1 with only 200 file samples for quick development.
Its fold is 0 to indicate the quick_dev. You can't create this through your files, unless you're able to breakpoint right before the save and initialize the fold_id to 0.

## Testing the dataset if it loads properly
```
python data_loader.py
```

# Running a classification experiment
Run `python training_lstm.py` to train and test the classifier. Below is a breakdown of the arguments:
- **-e**, **--epochs**: epochs (default: 20)
- **--train_fold**: Training Fold (default: 0)
- **--test_fold**: Testing Fold (default: 0)
- **--useGPU_f**: Flag to use GPU (STORE_FALSE)(default: True)
- **--batchSize**: batch size (default: 1)
- **--net**: net model(default:VGG)

```
python training_lstm.py -e 1 --train_fold 1 --test_fold 3 --useGPU_f --batchSize 1
```


