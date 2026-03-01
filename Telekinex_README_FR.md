# Telekinex --- Contrôle Cerveau-Robot pour l'Automatisation Industrielle

Telekinex décode des signaux EEG non invasifs en commandes en temps réel
pour un robot humanoïde destiné à l'automatisation des tâches en usine.
Un opérateur peut diriger un humanoïde Unitree G1 pour des tâches de
prise et dépose (pick-and-place), de transport et de navigation à l'aide
de signaux cérébraux, de commandes vocales ou de contrôles manuels ---
le tout visualisé sur un tableau de bord web en direct.

Développé en 18 heures pour le hackathon Kernel & Dimensional VC Track.

------------------------------------------------------------------------

## Architecture

Navigateur (Vanilla JS) → WebSocket → Backend FastAPI → SimulationBridge
→ MuJoCo

Trois canaux d'entrée : 1. Signaux cérébraux (EEG) --- Classifieur ONNX
5 classes (Poing droit, Poing gauche, Deux poings, Tapotement langue,
Relaxation) 2. Commandes vocales --- Instructions composées multi-étapes
3. Contrôles manuels --- Clavier (WASD) ou tableau de bord (modes Direct
et BCI)

------------------------------------------------------------------------

## Prérequis

-   Python 3.10+
-   Jeu de données EEG (900 fichiers .npz)
-   Modèle ONNX optionnel
-   MuJoCo optionnel
-   Node.js 18+ optionnel

------------------------------------------------------------------------

## Installation

git clone https://github.com/ouazmourad/ThoughtLink.git cd ThoughtLink
pip install -r requirements.txt

------------------------------------------------------------------------

## Variables d'environnement

Créer un fichier .env :

ELEVENLABS_API_KEY= ELEVENLABS_VOICE_ID=

------------------------------------------------------------------------

## Lancement

Application complète : PYTHONPATH="." python run.py Ouvrir
http://localhost:8000

------------------------------------------------------------------------

## Stack Technique

-   ML : PyTorch, EEGNet (12.6K paramètres), ONNX Runtime
-   Simulation : MuJoCo, Unitree G1
-   Backend : FastAPI, WebSocket, Uvicorn
-   Voix : ElevenLabs TTS, Web Speech API
-   Frontend : JavaScript Vanilla, HTML5 Canvas
