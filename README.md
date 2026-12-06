# AI News Generator

A Streamlit app that drafts a blog-style article on any topic using Google Gemini. Enter a topic, adjust the creativity (temperature), generate the article, and download it as Markdown.

## Features

- Topic input and temperature slider in the sidebar
- Article generation with the Gemini API (`google-generativeai`)
- Markdown output with a download button

> An earlier multi-agent version built on CrewAI is kept as commented-out code in `newsgen.py`. The current app calls Gemini directly.

## Run locally

```bash
pip install streamlit python-dotenv google-generativeai
echo "GEMINI_API_KEY=your-key" > .env
streamlit run newsgen.py
```

## Tech stack

Python · Streamlit · Google Gemini API

## Ideas for improvement

- Multi-language output
- Web research step for source-backed articles
- More formatting options

## License

[MIT](LICENSE)
