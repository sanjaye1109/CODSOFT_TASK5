# Handwritten Text Generation - VS Code Project

## Folder contents
- `handwritten_text_generation.ipynb` - complete notebook
- `dataset/english.csv` and `dataset/Img/` - supplied handwritten character dataset

## Run on Windows with VS Code
1. Extract this project ZIP.
2. Open the extracted `HandwrittenTextRNN_Project` folder in VS Code.
3. Open Terminal and run:
   ```powershell
   py -3.12 -m venv venv
   .\venv\Scripts\Activate.ps1
   python -m pip install --upgrade pip
   python -m pip install tensorflow numpy pandas matplotlib pillow scikit-learn ipykernel
   ```
4. Install the Microsoft Python and Jupyter VS Code extensions if needed.
5. Open `handwritten_text_generation.ipynb`.
6. Click Select Kernel and choose `venv (Python 3.12)`.
7. Run notebook cells from top to bottom. The notebook locates `dataset/english.csv` automatically.
8. The final cells generate `generated_handwritten_text.png` and save the trained model.

## Notes
This dataset contains isolated character images. The model generates one image per character and joins them; it does not generate connected cursive handwriting.
