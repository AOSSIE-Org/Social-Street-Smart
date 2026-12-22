# Social Street Smart

Social Street Smart is a Chrome extension aimed at making the internet a safer and more productive space for users. It addresses issues like abusive language, fake news, clickbait, malicious websites, and security attacks.

## Project Overview

- **Frontend**: Chrome extension built with React and TypeScript
- **Backend**: Multiple Python-based APIs for various detection tasks
- **ML Models**: Pre-trained models for clickbait, hate speech, and fake news detection

## Features

- Clickbait detection
- Hate speech detection
- Fake news detection
- Disinformation in images detection
- Web activity tracking
- Website reputation checking

## Quick Start

### Prerequisites

- Node.js (v14+)
- Python (v3.8+)
- Docker and Docker Compose

### Frontend (Chrome Extension)
Follow these steps to set up the frontend locally:
1.  Navigate to the client directory:

```bash
cd client
```

2.  Install dependencies:

```bash
npm install
```

3.  Run in Development Mode:
Currently, the `npm run build` script is being updated. To test the extension, use:

```bash
npm run dev
```

4.  Load the extension in Chrome:

- Open Chrome and navigate to `chrome://extensions/`
- Enable Developer mode in the top right
- Click Load unpacked and select the `client` (or `dist` if created) folder

- Open Chrome and go to `chrome://extensions/`
- Enable "Developer mode"
- Click "Load unpacked" and select the `dist` folder

Any changes to the source code require rebuilding the extension and reloading it in Chrome.

### Backend Servers

1.  Navigate to the server directory:
```bash
cd server

```
2.  Start services with Docker:
```bash
docker compose up

```

## Project Structure

```
Social-Street-Smart/
├── client/                 # Frontend (Chrome extension)
├── server/                 # Backend services
│   ├── clickbait/
│   ├── hate-speech/
│   ├── fake-news/
│   ├── image-api/
│   └── news-origin/
├── ML/              # Machine learning models
│   ├── clickbait/
│   ├── hate-speech/
│   └── fake-news/
└── docker-compose.yml
```

## API Endpoints

- Clickbait API: `http://localhost:5000/predict`
- Hate Speech API: `http://localhost:5001/predict`
- Fake News API: `http://localhost:5002/predict`
- Image Disinformation API: `http://localhost:5003/analyze`
- News Origin API: `http://localhost:5004/origin`

`docker compose up` starts all of these services locally.

### Deployed Docker Images on Render

- DockerHub: https://hub.docker.com/repository/docker/vishav9933
- Click bait API: https://sss-click-bait-latest.onrender.com/
- SSL API: https://sss-ssl-latest.onrender.com/
- Hate speech API: https://sss-hate-speech-latest.onrender.com/
- FakeNews API: https://social-street-smart-latest.onrender.com/

## Extracting Data and Models

Some data and models are too large to be included in the GitHub repository. Follow these steps to obtain and set up the necessary files:

### Fake News Model

1. Download the Fake News datasets from Kaggle: [AOSSIE Fake News Detection Datasets](https://www.kaggle.com/ad6398/aossie-fake-news-detection-datasets)
2. Extract and place the files in `server/fakeNewsAPI/ML/` and `server/fakeNews/predictions/ML/`
3. Download the GloVe word embeddings (glove.6B.100d.txt) from [Stanford NLP](https://nlp.stanford.edu/projects/glove/) and place it in both directories mentioned above

### Click-Bait Model

1. Download the Click-Bait dataset from Kaggle: [AOSSIE Click-Bait Dataset](https://www.kaggle.com/ad6398/aossie-click-bait-dataset)
2. Extract and place the files in the appropriate directory under `ML/clickbait/`

### Google News Vectors

1. Download the Google News vector dataset from Kaggle: [Google News Vectors](https://www.kaggle.com/datasets/adarshsng/googlenewsvectors)
2. Extract and place the files in the appropriate directory under `ML/`

### Toxic Comment/Hate Speech Models

1. Download the GloVe word embeddings (glove.6B.zip) from [Stanford NLP](https://nlp.stanford.edu/data/glove.6B.zip)
2. Extract and place the files in `Toxic Comment/Data/glove.6B/`
3. Download the Toxic Comment Classification Challenge dataset from Kaggle: [Jigsaw Toxic Comment Classification Challenge](https://www.kaggle.com/c/jigsaw-toxic-comment-classification-challenge/data)
4. Extract and place the files in `Toxic Comment/Data/toxic-comment/`

### Image API Credentials

1. Follow the instructions in this video to generate Google App Credentials: [Generate Google App Credentials](https://youtu.be/1Oz5TfwvhfQ)
2. Save the generated JSON file as `GoogleAppCreds.json` in `server/imageAPI/tmp/`

### News Origin API Key

1. Go to [Google Custom Search API](https://developers.google.com/custom-search/v1/introduction)
2. Click on "Get a Key" and follow the instructions to create a new project and generate an API key
3. Create a `.env` file in `server/News_Origin/` and add your API key:
   ```
   GOOGLE_API_KEY=your_api_key_here
   ```

## Code Style

- For Python: Follow PEP 8
- For JavaScript/TypeScript: Use ESLint with the project's configuration

## Contributing

We welcome contributions to Social Street Smart! Please see [CONTRIBUTING.md](CONTRIBUTING.md).

## License

This project is licensed under the CC-By-NC-ND 4.0 License - see the [LICENSE](LICENSE) file for details.

[![License](https://i.creativecommons.org/l/by-nc-nd/4.0/88x31.png)](http://creativecommons.org/licenses/by-nc-nd/4.0/)

## Acknowledgements

- [AOSSIE](https://aossie.gitlab.io/) for organizing and supporting this project
- All contributors and mentors who have helped shape Social Street Smart
