
# Dog Breed Identification using Transfer Learning

## Project Structure
- dataset/ (Add train and val folders with breed subfolders)
- model/ (Saved model will be stored here)
- training_script.py (Train the model)
- prediction_script.py (Predict breed)
- requirements.txt

## How to Run in Google Colab

1. Upload dataset in correct folder structure:
   dataset/train/breed_name/images.jpg
   dataset/val/breed_name/images.jpg

2. Install dependencies:
   !pip install -r requirements.txt

3. Run training:
   !python training_script.py

4. Run prediction:
   !python prediction_script.py
