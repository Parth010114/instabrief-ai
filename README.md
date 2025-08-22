<<<<<<< HEAD
# InstaBrief AI

An AI-powered document summarization tool that processes multi-page PDFs, extracts text and images, summarizes content, and generates captions for embedded visuals like charts or diagrams.

## 🚀 Features

- **PDF Processing**: Extract text, images, and tables from multi-page PDFs
- **AI Text Summarization**: Generate concise summaries using Hugging Face BART model
- **Image Captioning**: Automatically generate descriptive captions for charts, diagrams, and images
- **Modern Web Interface**: Clean, responsive UI built with Next.js and Tailwind CSS
- **Fast API Backend**: Efficient document processing with FastAPI
- **Cloud Deployment**: Ready for deployment on Vercel (frontend) and Render (backend)

## 🏗️ Architecture

### Frontend (Next.js)
- File upload interface with drag-and-drop support
- Real-time processing status updates
- Responsive design with Tailwind CSS
- Display summaries, captions, and processing results

### Backend (FastAPI)
- PDF content extraction using PyMuPDF
- AI model integration via Hugging Face Inference API
- RESTful API endpoints for document processing
- CORS support for frontend communication

### AI Models
- **Text Summarization**: `facebook/bart-large-cnn` for generating concise summaries
- **Image Captioning**: `nlpconnect/vit-gpt2-image-captioning` for visual content description

## 🛠️ Tech Stack

- **Languages**: Python, JavaScript/TypeScript
- **Frontend**: Next.js, Tailwind CSS
- **Backend**: FastAPI, PyMuPDF
- **AI/ML**: Hugging Face Transformers, BART, ViT-GPT2
- **Deployment**: Vercel (frontend), Render (backend)
- **APIs**: Hugging Face Inference API

## 📋 Prerequisites

- Python 3.8+
- Node.js 16+
- Hugging Face API key ([Get one here](https://huggingface.co/settings/tokens))

## 🚀 Quick Start

### 1. Clone the Repository
```bash
git clone https://github.com/Parth010114/instabrief-ai.git
cd instabrief-ai
```

### 2. Backend Setup
```bash
cd backend
python -m venv venv
source venv/bin/activate  # On Windows: venv\Scripts\activate
pip install -r requirements.txt

# Set your Hugging Face API key
export HUGGINGFACE_API_KEY="your_api_key_here"

# Run the backend
uvicorn main:app --reload
```

### 3. Frontend Setup
```bash
cd frontend
npm install
npm run dev
```

### 4. Access the Application
- Frontend: http://localhost:3000
- Backend API: http://localhost:8000
- API Documentation: http://localhost:8000/docs

## 📁 Project Structure

```
instabrief-ai/
├── backend/
│   ├── main.py              # FastAPI application
│   ├── requirements.txt     # Python dependencies
│   └── .env.example        # Environment variables template
├── frontend/
│   ├── components/          # React components
│   ├── pages/              # Next.js pages
│   ├── styles/             # CSS and Tailwind styles
│   └── package.json        # Node.js dependencies
├── .gitignore              # Git ignore rules
└── README.md               # Project documentation
```

## 🔧 Configuration

### Environment Variables

Create a `.env` file in the backend directory:

```bash
# Backend/.env
HUGGINGFACE_API_KEY=your_huggingface_api_key_here
PORT=8000
HOST=0.0.0.0
```

### Hugging Face Models

The application uses these pre-trained models:
- **BART Large CNN**: Optimized for summarization tasks
- **ViT-GPT2**: Vision Transformer + GPT-2 for image captioning

## 📖 API Endpoints

- `GET /`: Health check and API information
- `POST /process-document`: Upload and process PDF documents
- `GET /health`: Service health status

## 🚀 Deployment

### Frontend (Vercel)
1. Connect your GitHub repository to Vercel
2. Set build command: `npm run build`
3. Set output directory: `.next`
4. Deploy automatically on push to main branch

### Backend (Render)
1. Create a new Web Service on Render
2. Connect your GitHub repository
3. Set build command: `pip install -r requirements.txt`
4. Set start command: `uvicorn main:app --host 0.0.0.0 --port $PORT`
5. Add environment variables (HUGGINGFACE_API_KEY)

## 🤝 Contributing

1. Fork the repository
2. Create a feature branch (`git checkout -b feature/amazing-feature`)
3. Commit your changes (`git commit -m 'Add some amazing feature'`)
4. Push to the branch (`git push origin feature/amazing-feature`)
5. Open a Pull Request

## 📝 License

This project is licensed under the MIT License - see the [LICENSE](LICENSE) file for details.

## 🙏 Acknowledgments

- [Hugging Face](https://huggingface.co/) for providing the AI models
- [PyMuPDF](https://pymupdf.readthedocs.io/) for PDF processing capabilities
- [FastAPI](https://fastapi.tiangolo.com/) for the modern Python web framework
- [Next.js](https://nextjs.org/) for the React framework

## 📞 Support

If you have any questions or need help, please open an issue on GitHub or contact the maintainers.

---

**Built with ❤️ for efficient document processing and AI-powered insights**
=======
# instabrief-ai
>>>>>>> 944a5167711d667920cf41c0f76fbbb3e88d25d6
