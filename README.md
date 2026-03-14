# ✨ AI Document Summarizer

A powerful Spring Boot application that leverages AI to automatically summarize documents and describe images. Upload files through a beautiful web interface or REST API, and get instant AI-generated insights powered by Ollama.

![Application Preview](https://via.placeholder.com/800x400/7dd4af/c9b8f0?text=AI+Document+Summarizer)

## 🌟 Features

- **Multi-format Support**: Upload PDFs, Word documents, images, and more
- **AI-Powered Summaries**: Automatic document summarization using Llama 3
- **Image Description**: Detailed image analysis with Llava multimodal model
- **Web Interface**: Beautiful, responsive UI with drag-and-drop upload
- **REST API**: Full programmatic access to all features
- **File Management**: Upload, download, view, and delete files
- **MongoDB Storage**: Persistent metadata storage
- **Real-time Processing**: Instant AI processing with progress feedback

## 🚀 Quick Start

### Prerequisites

- **Java 17** or higher
- **Maven 3.6+**
- **MongoDB** (local or cloud instance)
- **Ollama** with models installed:
  ```bash
  ollama pull llama3
  ollama pull llava
  ```

### Installation

1. **Clone the repository**
   ```bash
   git clone https://github.com/yourusername/file-summarizer.git
   cd file-summarizer
   ```

2. **Configure MongoDB**
   - Ensure MongoDB is running on `mongodb://localhost:27017/filesummarizer`
   - Or update `application.properties` with your connection string

3. **Start Ollama server**
   ```bash
   ollama serve
   ```

4. **Run the application**
   ```bash
   ./mvnw spring-boot:run
   ```

5. **Open your browser**
   ```
   http://localhost:8090
   ```

## 📖 Usage

### Web Interface

1. Navigate to `http://localhost:8090`
2. Drag and drop files or click to select
3. Supported formats: PDF, DOCX, DOC, TXT, PNG, JPG, JPEG, GIF, BMP
4. View AI-generated summaries instantly
5. Download original files or manage uploads

### REST API

#### Upload Files
```bash
curl -X POST http://localhost:8090/files/upload \
  -F "files=@document.pdf" \
  -F "files=@image.jpg"
```

#### List Files
```bash
curl http://localhost:8090/files
```

#### Get File Details
```bash
curl http://localhost:8090/files/{id}
```

#### Download File
```bash
curl -O http://localhost:8090/files/{id}/download
```

#### Delete File
```bash
curl -X DELETE http://localhost:8090/files/{id}
```

## 🛠️ Technology Stack

- **Backend**: Spring Boot 3.2.3
- **Database**: MongoDB
- **AI Engine**: Ollama (Llama 3, Llava)
- **Text Extraction**: Apache Tika
- **Web Framework**: Spring WebFlux
- **Frontend**: Vanilla HTML/CSS/JavaScript
- **Build Tool**: Maven
- **Language**: Java 17

## ⚙️ Configuration

Key settings in `application.properties`:

```properties
# Server
server.port=8090

# MongoDB
spring.data.mongodb.uri=mongodb://localhost:27017/filesummarizer

# File Upload
spring.servlet.multipart.max-file-size=50MB
spring.servlet.multipart.max-request-size=100MB

# AI Models
app.ollama.base-url=http://localhost:11434
app.ollama.text-model=llama3
app.ollama.image-model=llava
```

## 📁 Project Structure

```
file-summarizer/
├── src/main/java/com/example/filesummarizer/
│   ├── FileSummarizerApplication.java
│   ├── config/
│   │   └── WebClientConfig.java
│   ├── controller/
│   │   └── FileController.java
│   ├── exception/
│   │   ├── FileNotFoundException.java
│   │   ├── FileProcessingException.java
│   │   └── GlobalExceptionHandler.java
│   ├── model/
│   │   └── FileDocument.java
│   ├── repository/
│   │   └── FileDocumentRepository.java
│   └── service/
│       ├── AiService.java
│       ├── FileStorageService.java
│       └── TextExtractionService.java
├── src/main/resources/
│   ├── application.properties
│   └── static/
│       └── index.html
└── pom.xml
```

## 🤝 Contributing

1. Fork the repository
2. Create a feature branch (`git checkout -b feature/amazing-feature`)
3. Commit your changes (`git commit -m 'Add amazing feature'`)
4. Push to the branch (`git push origin feature/amazing-feature`)
5. Open a Pull Request

## 📄 License

This project is licensed under the MIT License - see the [LICENSE](LICENSE) file for details.

## 🙏 Acknowledgments

- [Spring Boot](https://spring.io/projects/spring-boot) for the robust framework
- [Ollama](https://ollama.ai/) for local AI model serving
- [Apache Tika](https://tika.apache.org/) for document parsing
- [MongoDB](https://www.mongodb.com/) for data persistence

---

**Made with ❤️ and AI**</content>
<parameter name="filePath">C:\Users\harshit rana\IdeaProjects\file-summarizer\README.md
