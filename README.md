# Shap-E Colab Tutorial — Text to 3D

This project contains a Google Colab notebook tutorial for OpenAI Shap-E.

## What the notebook does

- Installs Shap-E in Google Colab
- Loads the text-to-3D model
- Generates a 3D object from a text prompt
- Displays a large rotating preview
- Exports the result as a `.ply` mesh file

## How to use

1. Open `Shap_E_Tutorial_Text_to_3D.ipynb` in Google Colab.
2. Go to **Runtime > Change runtime type > GPU**.
3. Run all cells from top to bottom.
4. Change the `PROMPT` variable to generate your own object.
5. Download the exported `.ply` files from `/content/shap-e-outputs.zip`.

## Push to GitHub

```bash
git init
git add .
git commit -m "Add Shap-E Colab tutorial"
git branch -M main
git remote add origin https://github.com/YOUR_USERNAME/YOUR_REPOSITORY.git
git push -u origin main
```

## Notes

Shap-E is GPU-intensive. If rendering is slow, reduce `RENDER_SIZE` in the notebook.
