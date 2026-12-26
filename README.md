# Background Remover

> A Streamlit web app that removes the background from a photo.

Upload a JPG or PNG and the app shows the original next to a version with the background removed. The work is done locally by the `rembg` library.

## Files

- `main.py` - the whole application
- `Screenshot 2024-03-01 011131.png`, `Screenshot 2024-03-01 011243.png`, `Screenshot 2024-03-01 011540.png` - app screenshots

## Getting started

```bash
git clone https://github.com/DURKESH-KUMAR/BACKGROUD-REMOVER-WEB.git
cd BACKGROUD-REMOVER-WEB
```

```bash
pip install streamlit "rembg[cpu]" pillow
streamlit run main.py
```
The first run downloads the `rembg` model, so it takes longer.

## Author

**Durkesh Kumar S** - [GitHub](https://github.com/DURKESH-KUMAR) | [LinkedIn](https://www.linkedin.com/in/durkeshkumar)
