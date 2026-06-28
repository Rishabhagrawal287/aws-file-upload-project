# AWS Serverless File Upload System

## 🚀 Live Demo
http://rishabh-file-bucket.s3-website.us-east-2.amazonaws.com

## 📋 Project Overview
A complete serverless file upload system built with AWS and React.js. Users can upload files directly to S3, view a list of uploaded files, and track metadata in DynamoDB - all without managing any servers.

## 🏗️ Architecture

\\\
┌─────────────┐      ┌──────────────┐      ┌─────────────────┐
│   React.js  │─────▶│  API Gateway │─────▶│  AWS Lambda     │
│   Frontend  │◀─────│  (REST API)  │◀─────│  (Node.js)      │
└─────────────┘      └──────────────┘      └─────────┬───────┘
       │                                              │
       ▼                                              ▼
┌─────────────┐                    ┌─────────────────────────────────┐
│  AWS S3     │                    │  DynamoDB                       │
│  (File      │                    │  (Metadata Storage)             │
│   Storage)  │                    │                                 │
└─────────────┘                    └─────────────────────────────────┘
\\\

## ✨ Features

- ✅ Upload files (images, PDFs, documents)
- ✅ View list of uploaded files with metadata
- ✅ Direct S3 uploads using presigned URLs
- ✅ Serverless architecture (no servers to manage)
- ✅ Automatic file metadata storage in DynamoDB
- ✅ Responsive React frontend

## 🛠️ Technologies Used

### Backend (AWS)
- **S3** - File storage
- **DynamoDB** - Metadata storage
- **Lambda** - Serverless functions (Node.js)
- **API Gateway** - REST API endpoints
- **IAM** - Security and permissions

### Frontend
- **React.js** - UI framework
- **Axios** - HTTP client for API calls
- **CSS** - Custom styling

## 📂 Project Structure

\\\
aws-upload-project/
├── backend/
│   ├── lambda/
│   │   ├── getUploadUrl.js      # Generates presigned S3 URLs
│   │   ├── saveMetadata.js       # Saves file metadata to DynamoDB
│   │   └── listFiles.js          # Retrieves file list from DynamoDB
│   └── package.json
├── frontend/
│   ├── src/
│   │   ├── components/
│   │   │   ├── FileUpload.js    # File upload component
│   │   │   └── FileList.js      # File list display component
│   │   ├── App.js               # Main application
│   │   ├── App.css              # Styling
│   │   └── index.js             # Entry point
│   ├── public/
│   └── package.json
└── README.md
\\\

## 🔧 AWS Resources Created

| Service | Resource Name | Region |
|---------|--------------|--------|
| S3 Bucket | rishabh-file-bucket | us-east-2 |
| DynamoDB Table | RMetadataFile | us-east-2 |
| Lambda | getUploadUrl | us-east-1 |
| Lambda | saveMetadata | us-east-1 |
| Lambda | listFiles | us-east-1 |
| API Gateway | FileUploadAPI | us-east-2 |

## 🌐 API Endpoints

| Method | Endpoint | Description |
|--------|----------|-------------|
| POST | /upload-url | Generate presigned upload URL |
| POST | /save-metadata | Save file metadata |
| GET | /list-files | Get list of all uploaded files |

## 🚀 How It Works

1. **User selects a file** - React app captures the file
2. **Get presigned URL** - Frontend calls /upload-url endpoint
3. **Upload to S3** - File uploads directly to S3 using presigned URL
4. **Save metadata** - Frontend calls /save-metadata with file info
5. **View files** - Frontend calls /list-files to display all uploads

## 🧠 Key Concepts

### Why Presigned URLs?
- **Security** - Never expose AWS credentials in frontend
- **Performance** - Direct upload to S3 (not through backend)
- **Scalability** - Backend doesn't handle file data

### Why Serverless?
- **Cost-effective** - Pay only for what you use
- **Auto-scaling** - Handles 1 or 1 million users
- **No server management** - Focus on code, not infrastructure

## 📸 Screenshots

*Add screenshots of your working app here*

## 🚧 Challenges Faced & Solutions

| Challenge | Solution |
|-----------|----------|
| Region mismatch between Lambda and DynamoDB | Updated Lambda region to us-east-2 |
| CORS errors blocking uploads | Enabled CORS on both API Gateway and S3 |
| Wrong DynamoDB partition key name | Updated code to use 'fileID' (uppercase I) |
| Nested git repository in frontend | Removed .git folder from frontend directory |

## 📦 Local Development

### Prerequisites
- Node.js (v18 or later)
- AWS CLI configured with appropriate credentials
- Git

### Setup

\\\ash
# Clone the repository
git clone https://github.com/Rishabhagrawal287/aws-file-upload-project.git
cd aws-file-upload-project

# Install backend dependencies
cd backend
npm install

# Install frontend dependencies
cd ../frontend
npm install

# Start frontend development server
npm start
\\\

## 🚀 Deployment

### Backend (AWS)
1. Create S3 bucket and DynamoDB table
2. Deploy Lambda functions
3. Create API Gateway with endpoints
4. Enable CORS on all services

### Frontend
\\\ash
# Build React app
npm run build

# Deploy to S3
aws s3 sync build/ s3://rishabh-file-bucket/
\\\

## 🤝 Contributing

This is a project created for learning purposes. Feel free to fork and enhance it!

## 📝 License

This project is open source and available under the [MIT License](LICENSE).

## 👤 Author

Rishabh Agrawal
- GitHub: [Rishabhagrawal287](https://github.com/Rishabhagrawal287)

---

**Built with ❤️ as part of an AWS interview project**
