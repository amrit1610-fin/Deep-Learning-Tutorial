# Email Classification Model Setup

## 📋 Instructions

Before running the TensorFlow Serving scripts, you need to prepare the trained models:

### Step 1: Train and Save the Model

1. Open the **Email Classification notebook** (`email_classification.ipynb`)
2. Run all cells to train the model
3. Save the model using:
```python
   model.save('saved_models/email_model/1')
```

### Step 2: Copy Models to This Directory

After saving the models, copy them to this directory:
```bash
# Copy the saved model folder
cp -r /path/to/email_classification/saved_models ./
```