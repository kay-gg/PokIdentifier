# Pokémon Card Info App

This is our capstone project for CSI-4999. This is a webapp where the user is able to upload a photo of a Pokemon card and get the card's info back. We do this by using the method outlined in Didier Lopes' project and paper [PokVault Rev](https://didierrlopes.github.io/pokemon-card-scanner-paper/). 

## Setup

Requires Python 3.10-3.13.

```bash
python -m venv .venv
.venv\Scripts\activate
pip install -r requirements.txt
```

The first run downloads the CLIP model, after that it stays cached on your computer.

## Run

From the project root:

```bash
python src/app.py
```

Then open http://127.0.0.1:5000 in your browser.

## Files

- `src/app.py`: Flask backend. This is what you run to start the app
- `src/embed.py`: CLIP image embeddings
- `src/match_embed.py`: Finds the closest cards
- `src/test_*.py`: Test files to make sure all requirements are setup and working
- `frontend/`: website files

## References

- [Pokémon Cards dataset, TheFusion21](https://huggingface.co/datasets/TheFusion21/PokemonCards)
- [TCGDex](https://tcgdex.dev/)
- [PokVault Rev. Didier Lopes](https://didierrlopes.github.io/pokemon-card-scanner-paper/)