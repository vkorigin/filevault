# FileVault

FileVault is a modern file uploading application for Google Cloud Storage. It features a clean interface with light/dark mode toggle and file management capabilities.

## Application Screenshots

### FileVault Interface

![FileVault](images/filevault.png)

### Delete File

![Delete File](images/delete-file.png)

This screen demonstrates the delete functionality. Clicking the delete button removes the file from the cloud storage and updates the table accordingly.

### Toggle Light/Dark Mode

![Toggle Light/Dark Mode](images/toggle.png)

This screen shows the light mode when you slide the toggle switch.

## Features

- Upload files to Google Cloud Storage.
- Save and retrieve file metadata.
- Delete files directly from the table.
- Light/Dark mode toggle.

## Prerequisites

- Node.js
- Google Cloud account with appropriate storage setup
- Google Cloud Storage bucket
- Appropriate credentials for Google Cloud

## Getting Started

### Clone the Repository

```bash
git clone https://github.com/yourusername/filevault.git
cd filevault
```

## Project Structure

```
filevault/
├── src/
│   ├── gcp-storage/
│   │   ├── public/
│   │   │   ├── app.js
│   │   │   ├── index.html
│   │   │   └── styles.css
│   │   ├── uploads/
│   │   ├── filesData.json
│   │   ├── .env.example
│   │   ├── index.js
│   │   ├── package.json
│   │   └── package-lock.json
├── images/
│   ├── filevault.png
│   ├── delete-file.png
│   ├── toggle.png
├── .gitignore
└── README.md
```

## Setup for Google Cloud Storage

### Configuration

Navigate to the `src/gcp-storage` directory and create a `.env` file based on the `.env.example`:

```
GCP_PROJECT_ID=your-gcp-project-id
GOOGLE_APPLICATION_CREDENTIALS=./service-account-key.json
GCS_BUCKET_NAME=your-bucket-name
PORT=3000
```

The service account needs permission to create and delete objects in the bucket (e.g. Storage Object Admin). If `GOOGLE_APPLICATION_CREDENTIALS` is left blank, Application Default Credentials (`gcloud auth application-default login`) are used.

### Install Dependencies

```
cd src/gcp-storage
npm install express multer dotenv @google-cloud/storage
```

## Running and Accessing the Application

```
node index.js
```

Open your browser and navigate to `http://localhost:3000`.

## Technologies Used

- Node.js
- Google Cloud Storage
- HTML, CSS, JavaScript

## To-Do

- [ ] **Use a Database for Persistent Data**: Replace the `filesData.json` with a database (e.g., MongoDB, PostgreSQL) to store file metadata persistently.

- [ ] **User Authentication**: Implement user authentication to manage user-specific files securely.

- [ ] **File Search and Filtering**: Add functionality to search and filter files in the table.

- [ ] **Drag and Drop Upload**: Enhance the upload feature with drag and drop functionality.

