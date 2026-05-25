# DocForge

DocForge automatically generates comprehensive documentation for your code, APIs, or projects. Paste code or describe your project and get professional docs with usage examples, API references, and architecture overviews powered by Xiaomi MiMo V2.5 Pro.

## Features

- **API Reference Generation**
- **Usage Examples**
- **Architecture Diagrams**
- **README Builder**
- **Changelog Generator**

## Tech Stack

- **Backend**: Python 3 + Flask
- **AI Model**: Xiaomi MiMo V2.5 Pro
- **Frontend**: Tailwind CSS
- **Deployment**: Vercel

## Local Development

```bash
pip install -r requirements.txt
python api/index.py
```

## API

```
POST /api/generate
Content-Type: application/json

{
  "input": "Your message here"
}
```

## Environment Variables

```
MIMO_API_KEY=your_key
MIMO_BASE_URL=https://llm.tbuglabs.com/v1
MIMO_MODEL=mimo/mimo-v2.5
```

## License

MIT
